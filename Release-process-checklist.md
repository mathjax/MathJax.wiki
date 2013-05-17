### At GitHub

1. All code changes are internally tested according to the MathJax [[Development Process]], and merged into the `mathjax/master` branch at GitHub. Repack and recombine the files to make sure they are consistent with the unpacked versions.
2. If this is a numbered release, the `vN.M-latest` branch is created, and a README-branch.txt file is made for the version number, and committed to the branch.  This makes the branch appear as a separate line in the network viewer.
3. The release is tagged in GitHub.  This causes a labeled distribution to be created (with the tag name) in the GitHub download manager.
3. Complete the [[Documentation update process]].
4. The download distribution should then be downloaded and smoke tested.

### At CDN

1. Upload the new version to the CDN
1. Set the custom headers for the fonts (see [[Managing Rackspace Cloud Files & CDN]])
2. Update all older releases of the version (i.e., update beta with release, update beta, release with latest etc).

### At mathjax.org

1. The download page should be updated to point to the new release.
1. Update the documentation page at http://www.mathjax.org/resources/docsindex/
2. A news announcement for the release is posted.  The post should
    * Describe what is new
    * Advise regarding the CDN propagation (clear browser cache etc)
    * Point to the release
    * Give instructions for reporting bugs, and refer questions to MathJax Users

### For the community

* Announcement should be posted to the User Groups at mathjax-dev and mathjax-users
    * Advise regarding the CDN propagation (clear browser cache etc)
* The new post should be announced on social media channels [[MathJax-web-presence]].