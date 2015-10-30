**As of `Version 0.1.18` of Lemonsync now uses the "Editing" theme in LemonStand, not the "Active" theme.**

Once installed, you can run `LemonSync` from the command line. To stop the program type `Ctrl-C`.

```
$ lemonsync --config=path/to/your/config.cfg   
```

If you named your config file `lemonsync.cfg`, the default config file name, you can optionally omit the --config flag from the command.

```
$ lemonsync
```

If you need to reset your theme you can pass the `--reset` argument to `LemonSync`. There are two
options for this argument, `local` and `remote`.

```
 $ lemonsync --config=path/to/your/config.cfg --reset=local   
```

This will completely replace the contents of `watch_dir` set in `path/to/your/config.cfg` with the contents of your remote theme. All files and folders except `/.git*` will be removed. **This is an advanced feature and should be used with caution!**

```
$ lemonsync --config=path/to/your/config.cfg --reset=remote   
```

This will completely replace the contents of your remote theme with the content in `watch_dir`, set in `path/to/your/config.cfg`.

**This is an advanced feature and should be used with caution! If not careful, you could end up deleting your entire remote theme!** 

## Getting Started

To get started using LemonSync, you should download the theme you will be editing from your LemonStand store. This can be down through the backend export option found at `/backend/cms/theme`. Once you have
your theme unzipped on your local machine, you can set the full path to the theme folder as your `watch_dir` directory in your configuration.

### Caching

By default, LemonStand caches all CMS objects (pages, partials, etc.). In order to use `LemonSync`, you will want to temporarily disable caching.

1. Log into your store as the administrator.
2. Navigate to `/backend/cms/settings` and select **Disable CMS cache
   for backend users**.

With this enabled, the cache will be skipped when a user is logged in to the backend, allowing you to always see the current versions of pages. **Note:** Caching will remain disabled only while the administrator is
logged in. Once logged out, caching will resume regardless of whether or not the CMS cache has been disabled.

### Pages

Any new pages that you add are automatically registered with LemonStand when uploaded. You can set properties on the page such as the `url` and `name` of the page, by adding a header to the top of the page. See below for an example.

```
---
template: inner
protocol: all
published: true
name: About
url: /about
---
```

Pages also need to be named following a specific structure. The filename must begin with `page-` and end with `.htm`. Pages without this format will be ignored by your LemonStand store. See below for an example.

```
page-contact.htm
```

### Templates

Similar to pages, you can set the properties on a template by adding a header to the of the template. See below for example.

```
---
content_type: ‘application/xml; charset=utf-8'
description: 'Used for XML sitemap'
---
```

Templates do not require the `page-` prefix, but end with `.htm`. See below for example.

```
sitemap.htm
```