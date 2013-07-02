# GitBot is our chat bot.
It tells us what's going on in our GitHub repo and does a few other things as well.

# Scripting
GitBot is scriptable using javascript and coffeescript. It can run some Hubot scripts but support is limited at this stage. *Currently scripting is broken anyway (on mono? it works at home) so I'll provide more details once I have it working.*

# Extensions
As well as scripting, you can write .Net extensions. Currently you need to put them in the GitBot assembly, but I may add support for loading them from external assemblies as well.

Basically, fork [GitBot's repo](https://github.com/Rophuine/GitHub-XMPP), add your extension in the right spot, and send me a pull request.

The 'right spot' is in the GitHub-XMPP project under XMPP/Bot. You just inherit from GitBot, override ReceiveGroupMessage, and provide functionality. Make sure you set MessageFilter in your constructor or you won't receive anything - you only get messages where the regex matches.

If you want to send messages, accept an IEventNotifier in your constructor and keep the reference around. You can call .SendText on it.

Look at TweetSearcher for a very simple example (most of the code is just for the twitter api), or Counter for a slightly more complex example.

Your class will be created as a singleton, so you can keep whatever state you need and your object will live as long as GitBot does.

# Testing
If you want to see it running for real, you need to set some values in the app config. The minimum options you need are:

XMPPServer, XMPPUser, XMPPPassword - GitBot logs in to the jabber account XMPPUser@XMPPServer

XMPPConferenceServer, XMPPRoom - The room GitBot logs in to.

I'll set up a testing account and room at some stage. Let me know if you're waiting for details and I'll get on it.