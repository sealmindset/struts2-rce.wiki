## Prerequisites

Let’s verify our cred’s still work.

`ssh -T git@github.com`

Verify the struts2-fixme folder is completely deleted from GitHub and the local source.

Create the repository in GitHub

`gh repo create struts2-fixme`

Copy all of the files from struts2-rce into struts2-fixed

`cp -R -n ~/<path of broken code>/struts2-rce/ ~/<path to copied>/struts2-fixme/`

Remove all of the .git folders and files from ~/<path to copied>/struts2-fixme/ 

## Demo the Fix

As you’ve seen I have code that is exploitable.  Again for the sake of time, I’ve made a copy of our bad code.  To verify its not fixed, lets run the Snyk test again.

`cd ~/<path to copied>/struts2-fixed/`

`snyk test --file=pom.xml --severity-threshold=critical`

Will the bad code still there, lets go ahead and fix it.  Let’s push this into the repository.

`git add *`

`git commit -m "Bad Code"`

`git push`