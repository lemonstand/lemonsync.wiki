**As of `Version 0.1.18` of Lemonsync now uses the "Editing" theme in LemonStand, not the "Active" theme.**

You need to create a configuration file, which can be named anything you like. However, naming the config file `lemonsync.cfg` (the default config name) will allow you to start LemonSync each time without defining the config file to look at. 

See below for an example which can be copied. Just be sure to change the values `api_key`, `api_access`, 
`watch_dir` and `store_host`. In order to obtain your `api_key` and `api_access` token, you will need to login to your store backend, and under the `Integrations` tab is a section named `API`, where you can 
generate a private API key for `LemonSync`.

```
[api]
api_host = https://YOUR_STORE.lemonstand.com
api_key = YOUR_API_KEY
api_access = YOUR_API_TOKEN

[dir]
watch_dir = /path/to/your/local/theme/
file_patterns = [ "*" ]
ignore_patterns = [ "*.tmp", "*.TMP", "*/.git*", "*.DS_STORE", "*/node_modules/*" ]

[store]
store_host = YOUR_STORE.lemonstand.com
```

**API Key/Token**

When you create a new API token/key only the user that created the API key decides which theme they will be "editing". It is user-specific, so take note and label the API keys you create. LemonSync will always edit the theme that the user who created the API token has set to "editing".

**Ignore File Patterns**

It is a good idea to add `.tmp` files to your list of ignored files because of the way some text editors work. [Sublime Text](http://www.sublimetext.com/) (Linux) and [Vim](http://www.vim.org/), for example, will create backup files (`*.tmp`) and then swap them in to replace the files you are editing on the disk. On Windows, these files usually end with the extension `.TMP`. If you're using any node packages in your project, please add the `node_modules` folder to the ignore list as well.

###Settings

* `api_host` [required]
   > Your lemonstand domain, eg. `https://YOUR_STORE.lemonstand.com`

* `api_key` [required]
  > Your `api_key` can only be obtained though the backend [LemonStand](https://lemonstand.com) interface for your store. 

* `api_access` [required]
  > Your `api_access` token is available in the backend of your store.

* `watch_dir` [required]
  > This is the directory that `LemonSync` will listen to changes on. 

* `file_patterns` [optional]
  > By default, `LemonSync` will listen to changes on all files, that are not specified in the `ignore_patterns` setting. Patterns are matched based on Unix style "globbing". Values need to be comma separated, and enclosed in square brackets.


   **Examples**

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