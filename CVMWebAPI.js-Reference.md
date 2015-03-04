1. [Getting Started](CVMWebAPI.js-Reference#getting-started)
2. [API Overview](CVMWebAPI.js-Reference#api-overview)
   * [Global Methods](CVMWebAPI.js-Reference#global-methods)
   * [Plugin Methods](CVMWebAPI.js-Reference#plugin-methods)
   * [Session Methods](CVMWebAPI.js-Reference#session-methods)
   * [Session Properties](CVMWebAPI.js-Reference#session-properties)

The CVMWebAPI.js library provides a high-level interface to the CernVM Web API plugin. It takes care most of the demanding operations, letting you enjoy only the useful functionality.

# Getting Started

First thing you should do after you include the library is to request API Access using the **CVM.startCVMWebAPI()** function:

```html
<script type="text/javascript" src="http://labs.wavesoft.gr/micro/js/cvmwebapi-1.0.js"></script>
<script type="text/javascript">

// Start CernVM Web API
CVM.startCVMWebAPI(
   function(plugin) {
   }
);

</script>
```

The the *successCallback* is called after the plugin is instantiated and initialised. The first argument is a <a href="CVMWebAPI.js-Reference#plugin-methods">WebAPIPlugin</a> object. Using this object you can request the creation of a session using the <a href="CVMWebAPI.js-Reference#requestsession">requestSession</a> function:

```javascript
function(plugin) {
   plugin.requestSession("http://example.com/vmcp.cgi?vm=33123", function(session) {
      // Now you can use your session in the 'session' variable.
   }
}
```

This function will either resume a previous instance of the given session or create a new one. In both cases, the configuration is obtained from the VMCP endpoint. You can check the [[VMCP Reference]] for more details on this topic.

# API Overview

## Global Methods

The following methods are exposed under the **CVM** namespace.

<table>
   <tr>
      <th align="left">void <a href="CVMWebAPI.js-Reference#startcvmwebapi">startCVMWebAPI</a></th>
      <td align="left">
         ( 
            function( <em>pluginInstance</em> ) <strong>successCallback</strong>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> (Optional)
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
         Initialise CernVM WebAPI application and connect to it. 

         This function performs a lot of heavy-lifting for the user. In detail, it tries to perform the following tasks in sequence:

<ol>
<li>Try to contact CernVM WebAPI Through it's websocket.</li>
<li>Try to launch it through `cernvm-webapi:` url handler.</li>
<li>If nothing happens a timeout occurs and the user is prompted to install the plug-in.</li>
<li>The library will keep polling until a connection becomes available.</li>
<li>Send handshake to the application and initiate context.</li>
<li>Call back to the user.</li>
</ol>

      </td>
   </tr>
</table>

## Plugin Methods

The following methods are exposed under the **CVM.WebAPIPlugin** class:

<table>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#hashypervisor">stopService</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      Shut down the CernVM WebAPI Process.

      This function is available only when you are interfacing the plug-in from a privileged domain (handshake with an authorization token). 
      </td>
   </tr>

   <tr>
      <th align="left">void <a href="CVMWebAPI.js-Reference#requestsession">requestSession</a></th>
      <td align="left">
         ( 
            string <strong>configURL</strong>,
            function( <em>session</em> ) <strong>successCallback</strong>,
            function( <em>message, code</em> ) <strong>failureCallback</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>request a new (or resume an existing) session. The library will take care of prompting the user accordingly and when a session is open it will fire the successCallback function.</p>
      </td>
   </tr>


   <tr>
      <th align="left">void <a href="CVMWebAPI.js-Reference#addeventlistener">addEventListener</a></th>
      <td align="left">
         ( 
            string <strong>eventName</strong>,
            function( ... ) <strong>eventHandler</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Register a function that will be called when the given event is fired.</p>
      </td>
   </tr>


   <tr>
      <th align="left">void <a href="CVMWebAPI.js-Reference#removeeventlistener">removeEventListener</a></th>
      <td align="left">
         ( 
            string <strong>eventName</strong>,
            function( ... ) <strong>eventHandler</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Unregister an event handler previously registered with the addEventListener function.</p>
      </td>
   </tr>

</table>

## Plugin Events

The following events are fired from the **CVM.WebAPIPlugin** class:

<table>
   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#started">started</a></th>
      <td align="left">
         ( 
            String <strong>progressMessage</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when a lengthy process is about to start.</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#completed">completed</a></th>
      <td align="left">
         ( 
            String <strong>progressMessage</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when a lengthy process has completed.</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#progress">progress</a></th>
      <td align="left">
         ( 
            String <strong>progressMessage</strong>,
            float <strong>progressPosition</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when during a lengthy process. The first argument is the name of the task being performed. The second one is a number between 0.0 (not started) and 1.0 (completed).</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#error">error</a></th>
      <td align="left">
         ( 
            String <strong>errorMessage</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when an error occurs.</p>
      </td>
   </tr>
</table>

## Session Methods

The following methods are exposed under the **CVM.WebAPISession** class:

<table>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#start">start</a></th>
      <td align="left">
         ( 
            Object <strong>macroValues</strong> = { }
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Boot the virtual machine if it's powered off, or resume it if it's pasued or hibernated. The <em>macroValues</em> parameter is a javascript object which contains the names and the values of the possible template variables that exist in the userData script. Consult the <a href="VMCP-Reference#configuration-parameters">VMCP Reference</a> for more details.</p>
      </td>
   </tr>

   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#stop">stop</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Stop the Virtual Machine.</p>
      </td>
   </tr>


   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#pause">pause</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Pause the Virtual Machine.</p>
      </td>
   </tr>

   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#resume">resume</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Resume the Virtual Machine.</p>
      </td>
   </tr>

   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#hibernate">hibernate</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Save the Virtual Machine on disk.</p>
      </td>
   </tr>

   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#reset">reset</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Issue a forced reboot to the Virtual Machine.</p>
      </td>
   </tr>

   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#close">close</a></th>
      <td align="left">
         ( 
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>Close the session by removing it's hypervisor reflection. This action performs a complete cleanup in the session but keeps the configuration.</p>
      </td>
   </tr>
</table>

## Session Events

The following events are fired from the **CVM.WebAPISession** class:

<table>
   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#started">started</a></th>
      <td align="left">
         ( 
            String <strong>progressMessage</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when a lengthy process is about to start.</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#completed">completed</a></th>
      <td align="left">
         ( 
            String <strong>progressMessage</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when a lengthy process has completed.</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#progress">progress</a></th>
      <td align="left">
         ( 
            String <strong>progressMessage</strong>,
            float <strong>progressPosition</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when during a lengthy process. The first argument is the name of the task being performed. The second one is a number between 0.0 (not started) and 1.0 (completed).</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#error">error</a></th>
      <td align="left">
         ( 
            String <strong>errorMessage</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when an error occurs.</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#stateChanged">stateChanged</a></th>
      <td align="left">
         ( 
            int <strong>stateCode</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when the virtual machine changes state (ex. powered off, started, paused).</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#resolutionChanged">resolutionChanged</a></th>
      <td align="left">
         ( 
            int <strong>width</strong>,
            int <strong>height</strong>,
            int <strong>colorDepth</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when the virtual machine changes it's screen resolution. This event is useful when you implement your own RDP window and you want to resize it dynamically.</p>
      </td>
   </tr>

   <tr>
      <th align="left"><a href="CVMWebAPI.js-Reference#apiStateChanged">apiStateChanged</a></th>
      <td align="left">
         ( 
            bool <strong>isAPIAvailable</strong>,
            String <strong>apiURL</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
      <p>This event is fired when the designated API port becomes available or unavailable. The second parameter is the URL the javascript library should contact.</p>
      </td>
   </tr>


</table>

## Session Properties

The following properties are exposed under the **CVM.WebAPISession** class:

<table>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#state">state</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The current (numeric) state of the session.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#stateName">stateName</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The current human-readable state of the session.</p>
      </td>
   </tr>


   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#ip">ip</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The IP address of the running VM.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#ram">ram</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The ammount of RAM allocated to the VM.</p>
      </td>
   </tr>


   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#disk">disk</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The amount of disk allocated to he new VM.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#version">version</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The CernVM version used in this session.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#version">flavor</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The CernVM Flavor used in this session.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#diskURL">diskURL</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The disk URL of the manually-specified disk used by the webapi.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#apiURL">apiURL</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The API URL to contact in order to interface with the Virtual Machine.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#rdpURL">rdpURL</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The RDP url to contact in order to display the VM screen.</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">SessionFlags</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#flags">flags</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The flags .</p>
      </td>
   </tr>

   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#executionCap">executionCap</a></th>
   </tr>
   <tr>
      <td colspan="3">
      <p>The execution cap to set to the new (or running) session. This value is expressed in percentage.</p>
      </td>
   </tr>

</table>