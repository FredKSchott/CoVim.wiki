####First...
1. Upgrade Vim. Upgrading from an older version can fix some of the wierder issues.
2. Make sure __everyone__ has the newest version of CoVim, as some updates have broken backwards compatibility.

***

- __I get an import error every time I start Vim__  
Make sure Vim is using a version of Python that includes Twisted (2.5+), and that it's linking to the right libraries. See [this post](https://github.com/Valloric/YouCompleteMe/issues/241) for more info on debugging & fixing.

- __No module named twisted.internet.protocol__  
See [Issue #63](https://github.com/FredKSchott/CoVim/issues/63)

- __Server Error: `env: python2: No such file or directory`__  
Make sure you have python installed. If you're still getting this error, you'll need to manually add the link: `ln -s /usr/bin/python /usr/local/bin/python2` .  

- __CoVim broke!!!__  
If something does go wrong don't worry, your document should still be there (or at least a few undo's away). But please do file an issue, and if possible screenshot the error message so that we can make CoVim better.