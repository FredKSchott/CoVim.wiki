# FAQ
__Q: How do I get the fastest experience?__  
A: For best performance, run CoVim on localhost and ssh onto the server remotely. Any lag will happen within your ssh session, but all communication between clients will remain on that one server. This will be more secure and dependable.

__Q: How do files work with CoVim? Are we all editing one file? Our own copies?__  
A: CoVim never saves a file. It simply modifies your buffer (whatever's being displayed in the window), so it's up to you to save a copy whenever you like.

__Q: Does CoVim support any sort of chat?__  
A: Not yet. You can share messages by typing them into the document, but if you need something more powerful / less messy use Skype, IRC, or any other group chat solution. AIM anyone?

__Q: Why doesn't CoVim support X?__  
A: New features are being added all the time. Check back in a bit. Or even better, contribute!

# Troubleshooting

#### First...
1. Upgrade Vim. Upgrading from an older version can fix some of the wierder issues.
2. Make sure __everyone__ has the newest version of CoVim, as some updates have broken backwards compatibility.

***
- __pip install isn't working__  
Make sure you have python installed. You can also try installing the python-dev package. See https://github.com/FredKSchott/CoVim/issues/70 for more info.

- __I've installed twisted, but Vim isn't able to find it!__  
Check out [this discussion](https://github.com/Lokaltog/powerline/issues/39) for information on fixing this.

- __I get an error that mentions a Python file named "threading.py"__  
Your current build of Vim won't work with CoVim. CoVim uses threading, and modifying the Vim buffer isn't entirely thread-safe. This isn't a problem in most builds, but there are a few common ones that will cause you problems. The most current build (at time of writing) works with CoVim.

- __I get an import error every time I start Vim__  
Make sure Vim is using a version of Python that includes Twisted (2.5+), and that it's linking to the right libraries. See [this post](https://github.com/Valloric/YouCompleteMe/issues/241) for more info on debugging & fixing.

- __No module named twisted.internet.protocol__  
See [Issue #63](https://github.com/FredKSchott/CoVim/issues/63)

- __Server Error: `env: python2: No such file or directory`__  
Make sure you have python installed. If you're still getting this error, you'll need to manually add the link: `ln -s /usr/bin/python /usr/local/bin/python2`. You may not have python-dev installed on your machine. Run ``sudo apt-get install python-dev` (or your environment's equivalent) to install.

- __CoVim broke!!!__  
If something does go wrong don't worry, your document should still be there (or at least a few undo's away). But please do file an issue, and if possible screenshot the error message so that we can make CoVim better.