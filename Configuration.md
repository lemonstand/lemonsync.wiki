_In order for_ `lemonsync` _to run correctly, you need to configure your environment. Here we will discuss the requirements for configuring your local environment._

There are a few steps to successfully configure your LemonSync environment:
1. Download your stores theme locally
2. Generate an API token for LemonSync to securely connect to your stores
3. Setup a configuration file locally to tie everything together

### Download Store Theme
_In order to work on our theme locally, we need to have our theme available locally._

* Go to your stores admin page
  - ie. `YOUR_STORE.lemonstand.com/backend/cms/theme`
* Select the appropriate theme and click export

![Generate a new API key here](https://s3.amazonaws.com/ls-docs/lemonsync_export_theme.png)

* A zip file will be downloaded by your browser
* Extract the contents into the `lemonstand_projects` folder. See the example below

```
+--- lemonstand_projects
|   \--- downloaded_theme_1
|       \--- pages, etc.
|       *--- theme.yaml
|   \--- downloaded_theme_2
|       \--- pages, etc.
|       *--- theme.yaml
|   *--- lemonstand.cfg
```
* Notes
  - The `theme.yaml` is important for lemonsync. Your local theme must have this file.
  - `lemonstand.cfg` is the config file used by lemonsync. In it you will define which theme to sync.

### Generate API Token

_In order to establish a secure connection with your LemonStand Store, API key credentials provided by your Store must be added to your `lemonstand.cfg` configuration file. The following will show you how to generate an API key for your store._

* The API keys can be generated in your Stores Admin Page
  - ie. `YOUR_STORE.lemonstand.com/backend/system/api`
* Generate a new API key in the Integrations > API section
* Use the generated keys in your `lemonstand.cfg` configuration file.

![Generate a new API key here](https://s3.amazonaws.com/ls-docs/lemonsync_api_key.png)

### Setup Configuration File
* Create a file called `lemonsync.cfg` in your `lemonstand_projects` folder.
* Open the file in your favorite text editor.
* Copy the following contents into `lemonsync.cfg`

```
[api]
api_host = https://YOUR_STORE.lemonstand.com
api_key = YOUR_PUBLIC_API_KEY
api_access = YOUR_API_TOKEN

[dir]
watch_dir = /path/to/your/local/theme/
file_patterns = [ "*" ]
ignore_patterns = [ "*.tmp", "*.TMP", "*/.git*", "*.DS_Store", "*/node_modules/*" ]

[store]
store_host = YOUR_STORE.lemonstand.com
```

* Paste the credentials for the API keys as found in the `Generate API Keys` section.


##### API Host

- `api_host` is the full URL of your store

Examples:

1. `https://my-curios-shop.lemonstand.com` - if your store name is _my-curios-shop_ and does not use a custom domain.
2. `https://my-curios-shop.ca` - if you have a custom domain and have SSL configured.

**Note: LemonSync will only modify the theme marked as the _editing theme_ for the user who owns this API key. You can put a theme into _editing_ mode by using the theme settings in the LemonStand backend.**

##### Watch Dir

The `watch_dir` should point to your local theme folder, which should have the `theme.yaml` file in it.

##### All Settings

* `api_host` [required]
   > Your full LemonStand domain

* `api_key` [required]
  > The  _Public Key_ of your LemonStand API key (created in your store administration panel)

* `api_access` [required]
  > The _API Token_ of your LemonStand API key (also available in your store administration panel)

* `watch_dir` [required]
  > This is the directory that `LemonSync` will listen to changes on.

* `file_patterns` [optional]
  > By default, `LemonSync` will listen to changes on all files, that are not specified in the `ignore_patterns` setting. Values need to be comma separated, and enclosed in square brackets.


##### Examples

   - Watch for changes only to `.js` and `.css` files.

      ```
      file_patterns = [ "*.js", "*.css" ]
      ```

   - Watch for changes in specific directories.

      ```
       file_patterns = [ "*/pages/*", "*/resources/*" ]
      ```
      This will match against all directories named `pages` and `resources` in your `watch_dir`. To watch on the root level `pages` and `resources` directories only, you need to specify the full path to the directories.

      ```
      file_patterns = [ "/full/path/to/pages/*", "/full/path/to/resources/*" ]
      ```

   - Watch for changes to specific files in directories.

      ```
      file_patterns = [ "*/pages/*.js", "*/resources/*.css" ]
      ```

* `ignore_patterns` [optional]
  > By default, `LemonSync` will ignore any `.tmp` and `git/` files. Patterns are matched based on Unix style "globbing". Values need to be comma separated, and enclosed in square brackets.

   - Ignore a specific file. This will ignore all occurrences of `file.ext` in any sub-directory.

      ```
      ignore_patterns = [ "*/file.ext" ]
      ```

      To match a file in a specific directory, the full path needs to be specified.

      ```
      ignore_patterns = [ "/full/path/to/file.ext" ]
      ```
   - Ignore directories.

      ```
      ignore_patterns = [ "*/directory/*" ]
      ```

      To match a specific directory you need to specify the full path.

      ```
      ignore_patterns = [ "/full/path/to/directory/*" ]
      ```

* `store_host` [required]
  > The host name of your store.

Once configured, you are ready to start [Using LemonSync](Usage) or return [Home](Home).