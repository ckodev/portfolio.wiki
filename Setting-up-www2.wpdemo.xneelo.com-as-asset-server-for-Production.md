In December 2022 the backup generator that powers the servers for www1.wpdemo.xneelo.com during loadshedding needed repairs which meant potentially switching production over to www2.wpdemo.xneelo.com as its asset server.  These are the steps we took to prepare www2: 

## Update the asset files on www2.wpdemo.xneelo.com
1. Add updated `content.xml` , `info.json` , `settings.dat` to **each** of the theme folders within `wp-content/uploads/themes/` on www2 via FTP. (ex. `wp-content/uploads/themes/athletic`)
2. Add updated `themes.json` file to `wp-content/uploads/themes/` on www2 via FTP.
3. [Create fresh WordPress zips](https://github.com/webnifico/wordpress/wiki/Prepare-WordPress-zip-files-for-opf-curated) containing an updated `xneelo-wpanel/define.php` file. Upload the zips to `wp-content/uploads/wordpress/` to www2 via FTP.
4. Add updated welcome-panel plugin zips to `wp-content/uploads/plugins/` on www2 via FTP. 
## Test that you have done this properly, by pointing one of the dev/QA servers to www2.wpdemo.xneelo.com. (dev3 for example)
5. Sign into Vault Secret Management via Okta and navigate to `secrets-opf/`.
6. Choose dev server you wish to update ex. `opf-mwp-dev3/`.
7. You will need to change the URL in `opf-api/OPF_CURATED_ROOT` & `opf-scheduler/OPF_CURATED_ROOT` to `https://www2.wpdemo.xneelo.com/wp-content/uploads`.
8. To make this change, click on `create new version +` on the top right corner of the page. This creates a copy of all the files on the page. Change only `OPF_CURATED_ROOT` and click save. 
9. You will also need to update the URL in `k8s/dev3/opf-ui.yml` and the `build image`. Since we were not adding anything new we didn't have a build image so we used the most recent one from MWP. ex. image `20221102-WP-1056.3bb1eea` 
10. Rebuild the kubePods from the command line `kubedev3 rollout restart deployment/opf-api` & `kubedev3 rollout restart deployment/opf-scheduler`
11. If everything has worked properly you should be able to create an instance that pulls all of its assets from www2.wpdemo.xneelo.com. 
12. Test this by inspecting the source the screen shot while selecting a theme during instance creation. 
