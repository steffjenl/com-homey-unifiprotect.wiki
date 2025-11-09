# Creating Users and API Keys

This guide provides step-by-step instructions for creating users and API keys for UniFi Protect and UniFi Access. These credentials are required for secure integration and automation.

---

## UniFi Protect

### Creating a User
1. Log in to your UniFi Protect web interface (usually https://<controller-ip>:7443 or https://<controller-ip>/protect/).
2. Go to **Admin & Users**.
3. Click **Create New**.
4. Enable Admin checkbox
5. Enable Restrict to local access only
6. Enter the required details (name, email, password, role).
7. Assign the appropriate permissions (Viewer, Operator, Admin, etc.).
8. Save the user.

### Creating an API Key (only needed for certain integrations)
1. Log in as the user you want to generate an API key for.
2. Go to **Settings** > **Control Plane** > **Integrations** (location may vary by version).
3. Click **Generate API Key**.
4. Copy and securely store the API key. You will not be able to view it again.

**Note:** API keys are tied to the user’s permissions. Use a dedicated user for integrations if possible.

---

## UniFi Access

### Creating a User (Only needed when you have UniFi Access)

### Creating an API Key
1. Log in as the user for whom you want to create an API key.
2. Go to **Settings** > **General** > **API Token** (location may vary).
3. Click **Create New**.
4. Copy and securely store the API key.

**Note:** API keys for UniFi Access may require specific permissions for device or event access. Always use least privilege.

---

## Security Recommendations
- Use dedicated users for API integrations.
- Restrict permissions to only what is necessary.
- Store API keys securely and rotate them regularly.
- Remove unused users and keys.

---

## Troubleshooting
- If you cannot find the API key section, ensure your controller is updated to the latest version.
- Some features may require admin privileges.
- Refer to official UniFi documentation for version-specific details.

---

## References
- [UniFi Protect Help Center](https://help.ui.com/hc/en-us/categories/360002378453-UniFi-Protect)
- [UniFi Access Help Center](https://help.ui.com/hc/en-us/categories/360002378473-UniFi-Access)

---

For further assistance, consult the official documentation or community forums.

