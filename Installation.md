1. Download the latest version from the <a href="https://github.com/axtonprice-dev/quickblaze-encrypt/releases">releases page</a>. 
2. Upload and extract the contents to your web server. You can also pull the repo with `git pull`.
3. Visit your domain installation directory or subdomain https://example.com/quickblaze-encrypt/

#### Extra: *If using MYSQL as storage method:*
<ul>
  <li>Update the database information in <code>/modules/Database_example.env</code>.</li>
  <li>Rename the configuration file to <code>Database.env</code>. <a href="#system-configurations">View example configuration</a>.</li>
</ul>

⚠️ *Don't delete the `.version`, `.config`, or `.cache` files once the installation has completed! They contains necessary version and configuration data, and removing them **will** cause issues!*