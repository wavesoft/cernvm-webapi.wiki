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

Hint: For osx might also need to install the `swig` package for M2Crypto.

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
        'disk' : 1024,
        'flags': 0x31
    }

    # Return the JSON-Encoded data
    return json.dumps( config )
```

You can find more information regarding the syntax of the `config` dict in the [VMCP Reference](VMCP-Reference#configuration-parameters)

You can now start again your server and make sure that you can access the following URL : http://test.local:5000/vmcp. This is going to be your <em>VMCP Endpoint</em>.

Now that we have our server, we will need to sign our response with our domain key. We are going to use the `sign()` function from the python example as described in the [Calculating VMCP Signature](Calculating-VMCP-Signature#user-content-python-function-using-m2crypto) page.

Let's modify the return function to sign the data first:

```python
    return json.dumps( sign( config, request.args.get('cvm_salt'), "private.pem" ) )
```

Our VMCP endpoint is now ready! You can test your setup by starting your server and making sure you don't get any errors when you visit http://test.local:5000/vmcp?cvm_salt=an1s4lt URL.

## Step 3 - Setting-up our demo website 

Now that we have our VMCP Server we are going to interface with the CernVM WebAPI application. From this point onwards, we are going to create web pages and we can benefit from the fact that we already have a flash server available in our set-up. Flask can serve static files, therefore we can create a directory called `static` next to vmcp-server.py. So far you should have the following directory structure:

```
 +-- private.pem
 +-- vmcp-server.py
 +-- static/
```

Let's start with our website. Create a new file `static/demo.html` and start with the following minimal template:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <title>CernVM WebAPI Demo</title>
        <style>
        body {
            font-family: Verdana, Tahoma, sans-serif;
            font-size: 14px;
        }
        </style>
    </head>
    <body>
    </body>
</html>
```

The very first and only thing we will have to do is to include the CernVM WebAPI library. This library will take care of most of the heavy-lifting for us.

```html
        <!-- Include the CernVM WebAPI Library -->
        <script type="text/javascript" src="http://cernvm.cern.ch/releases/webapi/js/cvmwebapi-2.0.1.js"></script>
```

We can also add jQuery for making our website a bit more fancy!

```html
        <!-- Include jQuery for easy DOM manipulation -->
        <script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
```

Now we are ready to start the development of our demo page. In the next section we are going to start interfacing with the CernVM WebAPI.

## Step 4 - Interfacing with CernVM WebAPI

There is a lengthy initialisation sequence that must be performed, which might even involve installing the CernVM WebAPI application by the user. Thankfully, the javascript library takes care of all this with a single call to the `.startCVMWebAPI()` function.

The function will fire the callback function specified when this initialisation sequence has been completed successfully. Let's have a look on this. Add the following snippet to your `<head>` section of demo.html:

```html
        <script type="text/javascript">

        // Initialize CernVM WebAPI & Callback when ready
        CVM.startCVMWebAPI(function(api) {

            alert('API Ready!');

        });

        </script>
```

When you visit http://test.local:5000/static/demo.html the library will try to interface with the CernVM WebAPI. If needed you will be prompted to install the application and if everything works out successfully, an alert message will pop-up saying 'API Ready'.

You are now ready to request a session!

## Step 5 - Requesting a session

In CernVM WebAPI Terms, a 'session' is a description of Virtual Machine even this refers to a running, paused or a VM that does not exist yet. Sessions are addressed by their <strong>name</strong> and can be protected with a <strong>secret</strong> key.

When a session is created, is 'locked' with it's secret key and cannot be accessed by anyone else without this key. This way if a website launches a VM, another website cannot modify that VM unless it knows the secret key of the first one.

For security purposes, only certified domains can launch VMs in a the user's computer. In order to validate the identify of each domain, a private key is allocated to them. The CernVM WebAPI application will check the domain the website is running in and will ask the designated VMCP endpoint for the configuration information. The response must be signed with the private key of that domain, otherwise the request is considered invalid.

During steps 1 and 2, we created a VMCP server for this purpose. Let's use it now to request a session, using the `api` instance we got on the previous step:

```javascript
            // Request a session through our VMC endpoint
            api.requestSession('http://test.local:5000/vmcp', function(session) {

                alert('Got session!');

            });
```

## Step 6 - Checking the session

As you have probably noticed by now we haven't yet mentioned anything about starting or stopping the session. That's because the `requestSession` just grants access to the session, while the session itself might be in any state. 

The session object fires various events regarding the session state. One of the most useful is the `stateChanged` event. Let's place a listener for it:

```javascript
                // Listen for state changes
                session.addEventListener('stateChanged', function(state) {
                    alert('Session in state # '+state);
                });
```

Alert messages are not very useful, so let's add some HTML in our `<body>`:

```html
        <div>Session is in <strong id="state-name">Unknown</strong> state</div>
```

And let's write a function using the state constants from the [Appendix](Appendix#session-state-codes) that translates them into human-readable names:

```javascript
            // Get the state name
            function stateName(state) {
                return [
                    "Missing",
                    "Available",
                    "Power Off",
                    "Saved",
                    "Paused",
                    "Running",
                ][state];
            }
```

And modify the previous event handler to update the HTML element:

```javascript
                // Listen for state changes
                session.addEventListener('stateChanged', function(state) {
                    $("#state-name").text( stateName(state) );
                });
```

## Step 7 - Controlling the session

One of the most useful features you probably want to do with your virtual machine is to start it! Or perhaps to stop it? ... any way, we are going to need some buttons for that. So let's update our HTML:

```html
        <div>
            <button id="start">Start</button>
            <button id="stop">Stop</button>
            <button id="pause">Pause</button>
            <button id="hibernate">Hibernate</button>
            <button id="resume">Resume</button>
            <button id="close">Close</button>
        </div>
````

And let's put our handlers:

```javascript
                $("#start").click(function(e){ session.start(); });
                $("#stop").click(function(e){ session.stop(); });
                $("#pause").click(function(e){ session.pause(); });
                $("#hibernate").click(function(e){ session.hibernate(); });
                $("#resume").click(function(e){ session.resume(); });
                $("#close").click(function(e){ session.close(); });
```

The session itself is implemented internally as a finite-state-machine and it can therefore jump from any state to any state. So feel free to click on any button regardless of the state of the Virtual Machine.

## Step 8 - Interfacing with the running VM

The CernVM WebAPI and the running instance communicates through a designated port called <strong>API Port</strong>. This port is specified in the VMCP configuration and is expected to server an HTTP (or compatible) server.

The application is periodically checking that port inside the VM and when it changes it's availability state, it fires the `apiStateChanged` event. Let's assume in our example that we have a webserver running inside the VM and we want to display a frame with it's serving contents the moment it becomes available.

Let's add an iframe in our HTML document:

```html
        <br />
        <iframe id="frame" src="http://www.google.com" frameborder="0" style="width: 100%; height: 400px; border: solid 1px #ddd; display: none;"></iframe>
```

And now let's handle the `apiStateChanged` event:

```javascript
                // Listen for API port availability
                session.addEventListener('apiStateChanged', function(isAvailable, url) {
                    if (isAvailable) {
                        $("#frame").show();
                        $("#frame").attr("src", url);
                    } else {
                        $("#frame").hide();
                    }
                });

```

## Step 9 - Showing some progress to the user

As you may have noticed by now, there are various tasks performed in the background, that you are not aware of. It's generally a good idea not to let the users wait in a blank screen, but rather show some progress. The CernVM WebAPI plugin fires four kinds of events for displaying progress: `started`, `progress`, `completed`, `failed`.

Let's start by adding a very elementary progress screen:

```html
        <div id="progress" style="background-color: rgba(0,0,0,0.4); position: absolute; left: 0; right: 0; top: 0; bottom: 0; text-align: center; padding-top: 200px; color: #FFF">
            Initializing
        </div>
```

Handle progress events:

```javascript
                // Handle progress messages
                session.addEventListener('started', function(message) {
                    $("#progress").text(message);
                    $("#progress").show();
                });
                session.addEventListener('progress', function(message, progress) {
                    $("#progress").text(message + " ["+Math.round(progress * 100)+"%]");
                });
                session.addEventListener('completed', function(message) {
                    $("#progress").hide();
                });
                session.addEventListener('failed', function(message) {
                    $("#progress").hide();
                    alert("Error: "+message);
                });
```

Keep in mind that such progress messages are also fired by the `api` instance, so let's handle them too:

```javascript
            // Handle progress messages
            api.addEventListener('started', function(message) {
                $("#progress").text(message);
                $("#progress").show();
            });
            api.addEventListener('progress', function(message, progress) {
                $("#progress").text(message + " ["+Math.round(progress * 100)+"%]");
            });
            api.addEventListener('completed', function(message) {
                $("#progress").hide();
            });
            api.addEventListener('failed', function(message) {
                $("#progress").hide();
                alert("Error: "+message);
            });
```

## Step 10 - Contextualizing the CernVM VM

CernVM Virtual Machines provide a mechanism called <em>contextualization</em> which is responsible for configuring an abstract virtual machine into a custom Virtual Machine.

CernVM WebAPI simplifies the contextualization process by allowing the user to specify a contextualization string through VMCP. If you remember from the second step, there was a 'userData' property in the configuration dict:

```python
        'userData' : "[amiconfig]\nplugins=cernvm\n[cernvm]\nusers=user:users:user\n",
```

The syntax of the userData could be either a cloud-init script or a [CernVM Contextualization Script](http://cernvm.cern.ch/portal/contextualisation). In our example we are just creating a user account, but it's very easy to start for example HTTPD at boot time:

```python
    # Separate contextualization data, so it's easier to edit
    userData = """
    [amiconfig]
    plugins=cernvm

    [cernvm]
    users=user:users:user
    services=httpd
    """
```

And don't forget to change the config dictionary:

```javascript
        'userData' : userData
```

If you are working with contextualization you are quickly going to realise that it's not possible to modify the  contextualization configuration. That's done intentionally in order to prohibit unauthorised modifications to the VM after it's booted. However it's still possible to have dynamic parts of your user-data script using <strong>userData Templates</strong>.

A template is a string with macros. Each macro has the following syntax: `${parameters}` or with an optional default value like this: `${parameters:default}`. The values for these macros can be specified from inside the javascript using the `.start({ ... })`. 

For a complete reference have a look at [userData Templates](VMCP-Reference#userdata-templates). 

Let's have a play by making the user password configurable:

```python
    # Separate contextualization data, so it's easier to edit
    userData = """
    [amiconfig]
    plugins=cernvm

    [cernvm]
    users=user:users:${user_password}
    services=httpd
    """
```

And then change your `.start()` function in javascript:

```javascript
                var password = window.prompt("Default password for 'user' account:");
                $("#start").click(function(e){ session.start({ 'user_password': password }); });
```

Questions?
