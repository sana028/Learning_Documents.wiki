# Docs for the Azure Web Apps Deploy action: https://github.com/Azure/webapps-deploy
# More GitHub Actions for Azure: https://github.com/Azure/actions
# More info on Python, GitHub Actions, and Azure App Service: https://aka.ms/python-webapps-actions 
name: Build and deploy Python app to Azure Web App - VisionProdWebApp
 
on:
  push:
    branches:
      - master
  workflow_dispatch:
 
env:
  APP_ENV: prod
  SSH_AUTH_SOCK: /tmp/ssh_agent.sock
  GIT_SSH_COMMAND: "ssh -o StrictHostKeyChecking=no"
  ZIPFILE: package.zip
 
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write

    steps:
      - name: Checkout Parent Repository with Submodules
        uses: actions/checkout@v2
        with:
          submodules: recursive
          fetch-depth: 0

      - name: 'Az CLI login'
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZUREAPPSERVICE_CLIENTID_VISION_PROD }}
          tenant-id: ${{ secrets.AZUREAPPSERVICE_TENANTID_43ACA2E0F9D442A989EE52E1CCDD2285 }}
          subscription-id: ${{ secrets.AZUREAPPSERVICE_SUBSCRIPTIONID_478825CE956D4D42A457A9D31429AE44 }}

      - name: Retrieve SSH Private Key from Azure Key Vault
        run: |
          mkdir -p ~/.ssh
          SECRET_VALUE=$(az keyvault secret show --name "ssh-key" --vault-name "Cylent-Vision-Prod" --query "value" -o tsv | base64 --decode)
          echo "::add-mask::$SECRET_VALUE"
          echo "$SECRET_VALUE" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ls -la ~/.ssh
          file ~/.ssh/id_rsa
      
      - name: Start SSH Agent and Add Key
        run: |
          eval "$(ssh-agent -s)"
          ssh-add ~/.ssh/id_rsa

      - name: Update and Verify Git Submodules
        run: |
          git submodule update --init --recursive
          git submodule status

      - name: Set up Python version
        uses: actions/setup-python@v5
 
        with:
          python-version: '3.11'

      - name: Create and start virtual environment
        run: |
          python -m venv venv
          source venv/bin/activate
 
      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements/${{ env.APP_ENV }}.txt --target .python_packages
 
      - name: Move Dependencies Inside 
        run: |
          mkdir -p .python_packages
          cp -r ../.python_packages/* .python_packages/ || true  # Move all files inside safely
          mkdir -p instance
          cp -r ../instance/. instance/ || true
          touch instance/config.py
          cat instance/${{ env.APP_ENV }}.py > instance/config.py
      - name: Create Release Artifact
        run: |
          zip -r ${{ env.ZIPFILE }} . -x '*.git*' '*.github/*'
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: python-app
          path: ${{ env.ZIPFILE }}
 
  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: 'Production'
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
    permissions:
      id-token: write #This is required for requesting the JWT
      contents: read #This is required for actions/checkout

    steps:
      - name: Download artifact from build job
        uses: actions/download-artifact@v4
        with:
          name: python-app
          path: ./artifact
 
      - name: Unzip artifact for deployment (Overwrite)
        run: |
          mkdir -p ./deployment
          unzip -o ./artifact/${{ env.ZIPFILE }} -d ./deployment
 
      - name: Login to Azure
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZUREAPPSERVICE_CLIENTID_VISION_PROD }}
          tenant-id: ${{ secrets.AZUREAPPSERVICE_TENANTID_43ACA2E0F9D442A989EE52E1CCDD2285 }}
          subscription-id: ${{ secrets.AZUREAPPSERVICE_SUBSCRIPTIONID_478825CE956D4D42A457A9D31429AE44 }}

      - name: 'Deploy to Azure Web App'
        uses: azure/webapps-deploy@v3
        id: deploy-to-webapp
        with:
          app-name: 'VisionProdWebApp'
          slot-name: 'Production'
          package: './deployment'