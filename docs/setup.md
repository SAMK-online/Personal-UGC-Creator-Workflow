# Setup Guide

This guide will walk you through the process of setting up the Personal UGC Creator Workflow.

## Prerequisites Installation

1. **Install n8n**
   ```bash
   npm install n8n -g
   ```

2. **Start n8n**
   ```bash
   n8n start
   ```
   Access the dashboard at `http://localhost:5678`

## Blotato Setup

1. **Create Account**
   - Visit [Blotato.com](https://www.blotato.com)
   - Sign up for an account
   - Verify your email

2. **Get API Credentials**
   - Go to Account Settings
   - Navigate to API section
   - Generate new API key
   - Copy the API key

3. **Connect Social Media**
   - Go to Connections
   - Add each platform you want to use
   - Follow platform-specific authentication steps
   - Note down account IDs for configuration

## Workflow Import

1. **Import Workflow**
   - Open n8n dashboard
   - Click "Workflows" in sidebar
   - Click "Import from File"
   - Select `workflow/blotato_final.json`

2. **Configure Credentials**
   - Open "Prepare Video" node
   - Add Blotato API key
   - Save changes

3. **Test Configuration**
   - Click "Execute Workflow"
   - Check for successful execution
   - Review generated content
   - Verify platform connections

## Customization

1. **AI Settings**
   - Adjust prompt templates
   - Modify content guidelines
   - Set industry preferences

2. **Video Settings**
   - Choose video templates
   - Set voice-over preferences
   - Configure animation settings

3. **Publishing Settings**
   - Set posting schedule
   - Configure platform preferences
   - Adjust content distribution

## Troubleshooting

- Check [Blotato Status](https://status.blotato.com)
- Verify API credentials
- Confirm platform connections
- Review error logs in n8n

## Next Steps

- Read [Configuration Guide](configuration.md)
- Review [Best Practices](best-practices.md)
- Join our community for support
