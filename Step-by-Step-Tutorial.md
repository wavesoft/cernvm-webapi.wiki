Welcome to the introduction tutorial for the *CernVM WebAPI* plugin. Here you will be guided step by step for how you can instantiate the plugin, create an instance, control it and then cleanup.

Let's start by creating an empty directory somewhere. For this entire tutorial, we are assuming that you are always on this directory.

---

## Step 1 - Setting-up a VMCP Endpoint

Before we even begin playing with the CernVM WebAPI we must provide a [VM Configuration Point](VMCP-Reference#wrapper) which is used for securely delivering the session information to the application.

The VMCP Endpoint is just a web server which just replies a signed JSON request. The private key for signing this request is give by the CernVM team to trusted domain administrators. For local testing purposes, the following private key can be used: [test.local domain key](Private-key-for-test.local). Save it to a file called <strong>private.pem</strong>.

Since the testing private key is issued for a local domain, we will have to modify the hosts file to create an alias to localhost (127.0.0.1) of the domain <strong>test.local</strong>, by adding to your machine's hosts file the following line:

    127.0.0.1       test.local

To edit this file on windows:
1. Open notepad with administrator privileges
2. Open the C:\Windows\System32\drivers\etc\hosts

Or on Mac OSX / Linux:
1. Open a terminal
2. Type sudo nano /etc/hosts
3. When done, press `CTRL+X`, `Y` and `ENTER` to save

## Step 2 - Writing a VMCP Server

The next step will be to write a small server which is going to provide our VMCP replies. The easiest way of getting started is to install the Flask python microframework. In addition we are going to need some cryptographic libraries. Assuming that you have pip installed in your system, use the following to install both of them:

    pip install Flask M2Crypto

To test you Flask installation, create a file called vmcp-server.py and paste the following hello world application:

```python
from flask import Flask
from flask import request 
app = Flask(__name__)

@app.route("/")
def hello():
    return "This is a VMCP server!"

if __name__ == "__main__":
    app.run(debug=True)
```

Run the application using `python vmcp-server.py` and open this link in the browser http://test.local:5000/.
If it works, you are ready to continue! Let's start by adding a route for the /vmcp URL:

```python
import json

...

@app.route("/vmcp")
def vmcp_sign():

    # The configuration for our new VM
    config = {
        'name' : 'My first VM',
        'secret' : 'pr0t3ct_this',
        'userData' : "[amiconfig]\nplugins=cernvm\n[cernvm]\nusers=user:users:user\n",
        'ram' : 128,
        'cpus' : 1,
        'disk' : 1024
    }

    # Return the JSON-Encoded data
    return json.dumps( config )
```

You can now start again your server and make sure that you can access the following URL : http://test.local:5000/vmcp. This is going to be your <em>VMCP Endpoint</em>.

Now that we have our server, we will need to sign our response with our domain key. We are going to use the `sign()` function from the python example as described in the [Calculating VMCP Signature](Calculating-VMCP-Signature#user-content-python-function-using-m2crypto) page.

Let's modify the return function to sign the data first:

```python
    return json.dumps( sign( config, request.args.get('cvm_salt'), "private.pem" ) )
```

Our VMCP endpoint is now ready! You can test your setup by starting your server and making sure you don't get any errors when you visit http://test.local:5000/vmcp?cvm_salt=an1s4lt URL.

## Step 3 - Interfacing with the plug-in

Now that we have our VMCP Server we are going to interface with the CernVM WebAPI application. From this point onwards, we are going to create web pages and we can benefit from the fact that we already have a flash server available in our set-up. Flask can serve static files, therefore we can create a directory called `static` next to vmcp-server.py. So far you should have the following directory structure:

```
 +-- private.pem
 +-- vmcp-server.py
 +-- static/
```

