> This will require an update as soon as the CDN is moved to Rackspace.
 
This is the process for releasing a hotfix to the CDN:

1. Prepare and test a branch with the fixes as per our regular development process
2. Merge to master and the release branch at GitHub, e.g v1.1-latest
3. Clone the release branch into a point release staging directory on our origin server, e.g. 1.1b
1. Set max-age for the beta directory to 1 hour. This requires a .htaccess file (see below)
1. Test
1. Symlink the release staging directory to the origin server mathjax/x.y-beta directory and announce it so people can test against it
1. Send warnings to the cdn-notify list 72 hours in advance 
1. 24 hours prior to release, set max-age on the current point release directory (e.g. 1.1a) to 1 hour, to minimize the time that browser caches might contain a mix of files from the previous and current releases. This requires a .htaccess file and touching all files in the directory (see below)
1. Symlink to the new release staging directory to mathjax/x.y-latest and mathjax/latest.
1. Send confirmation to the cdn-notify list, and update the download page at mathjax.org
1. Monitor for any issues.
1. 24 hours after the update, reset the max-age to 24 hours. This involves deleting the .htaccess file and touching all files in the directory. (see below)

We will not attempt to purge the CDN cache for hotfixes, but rather let them propagate normally.

Note that our policy is that we don't tag and package the hot fixes separately.  Thus, for example, the v1.1 archive is always the initial v1.1 release, and access to updates for your own server would be through git (by checking out the v1.1-latest branch, which already exists, and will contain the hot fixes), or through the GitHub interface by selecting the v1.1-latest branch in the branch list and then using the Download button there to get the automatically packaged copy. From the [documentation](http://www.mathjax.org/docs/1.1/installation.html#obtaining-mathjax-via-an-archive):

> If a packaged release receives any important updates, then those updates will be part of the branch for that version. The link to the .zip file in the download list will be the original release version, not the patched version. To obtain the patched version, use the Branches drop down menu (at the far left of the menus within the page) to select the release branch that you want (for example v1.1-latest), and then use the download button and the Download .tar.gz or Download .zip button to get the latest patched version of that release.

**Note:** The CDN notify announcements should contain this info, as should the download page. 


### Changing Max-Age

Changing the max-age for a file requires:

1. changing the Cache-Control header, e.g. Header set Cache-Control "max-age=3600"
1. changing the modification time of the file, allowing Cloudfront to take-up the new Cache-Control header.
 Installing a new version of a file achieves the same effect as step 2.

 Now, we probably want to control Cache-Control from a .htaccess file in the specific release or beta directory. Something like: 

```
mathjax/

     .htaccess # Cache-Control: "max-age=86400"

     1.1-beta/

         .htaccess # Cache-Control: "max-age=3600"

     1.1-latest/

         .htaccess # Cache-Control: "max-age=3600"
```

The mathjax/1.1-latest/.htaccess is deleted (or disabled) after the update day.

However, there are a few options for reducing / restoring max-age during the update.  The most appropriate one has to be evaluated for each release.

1. Don't change max-age at all. If there are no potential breakages caused by mixing old and new scripts then it doesn't much matter if there is potentially 24 hours of mixed content. This might be okay for minor hot fixes.
2. Change max-age only for files that will be changing. This option relies on Cloudfront not taking up HTTP header changes unless the modified time on a file is updated. To do this, one would have to make a list of files to be updated, and touch them 24 hours in advance to propagate the new max-age to Cloudfront, do the update, revert the max-age and touch them again after the update.
3. Change max-age for all files.  This is the same as 2, but one just recursively touches all the files.


### Doing the Update

In order to avoid to minimize the possibility for corrupting the origin server directories during an update, the preferred method of updating the origin server directories as to prepare the new release in a staging area, and then update via a single atomic symlink change.  This gives us a chance to carefully check the staged files, and avoids exposing a mix of old and new files on the origin server during the time the staged content is prepared.  

Of course, that doesn't prevent a mix of old an new files on the CDN servers, since they are only refreshed as they are requests.  The strategy for minimizing that period of mixing on the CDN servers is the adjustment of max-age settings described in the previous section.
