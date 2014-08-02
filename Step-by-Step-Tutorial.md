Welcome to the introduction tutorial for the *CernVM WebAPI* plugin. Here you will be guided step by step for how you can instantiate the plugin, create an instance, control it and then cleanup. Let's start!

---

## Step 1 - Setting-up a VMCP Endpoint

Before we even begin playing with the CernVM WebAPI we must provide a [VM Configuration Point](VMCP-Reference#wrapper) which is used for securely delivering the session information to the application.

The VMCP Endpoint is just a web server which just replies a signed JSON request. The private key for signing this request is give by the CernVM team to trusted domain administrators. For local testing purposes, the following private key can be used: [test.local domain key](Private-key-for-test.local).

