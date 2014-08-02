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

This function will either resume a previous instance of the given session or create a new one. In both cases, the configuration obtained from the VMCP endpoint. You can check the [[VMCP Reference]] for more details on this topic.

# API Overview

## Global Methods

The following methods are exposed under the **CVM** namespace.

<table>
   <tr>
      <th align="left">void <a href="CVMWebAPI.js-Reference#startcvmwebapi">startCVMWebAPI</a></th>
      <td align="left">
         ( 
            function( <em>pluginInstance</em> ) <strong>successCallback</strong>,
            function( <em>message, code</em> ) <strong>failureCallback</strong>
         )
      </td>
   </tr>
   <tr>
      <td colspan="2">
         Initialise application and connect to it. 

         This function performs a lot of heavy-lifting for the user. In detail, it tries to perform the following tasks in sequence:
         
      </td>
   </tr>
   <tr>
      <th align="left">void <a href="CVMWebAPI.js-Reference#startcvmwebapi">startCVMWebAPI</a></th>
      <td align="left">
         ( 
            function( <em>sessionInstance</em> ) <strong>successCallback</strong>
         )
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
      <th align="left">void <a href="CVMWebAPI.js-Reference#requestsession">requestSession</a></th>
      <td align="left">
         ( 
            string <strong>configURL</strong>,
            function( ) <strong>successCallback</strong>,
            function( <em>message, code</em> ) <strong>failureCallback</strong>
         )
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
      <th align="left">void <a href="CVMWebAPI.js-Reference#removeeventlistener">removeEventListener</a></th>
      <td align="left">
         ( 
            string <strong>eventName</strong>,
            function( ... ) <strong>eventHandler</strong>
         )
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
            Object <strong>macroValues</strong> = { },
            function( ) <strong>successCallback</strong> = <font color="#F06">undef</font>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> = <font color="#F06">undef</font>
         )
      </td>
   </tr>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#stop">stop</a></th>
      <td align="left">
         ( 
            function( ) <strong>successCallback</strong> = <font color="#F06">undef</font>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> = <font color="#F06">undef</font>
         )
      </td>
   </tr>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#pause">pause</a></th>
      <td align="left">
         ( 
            function( ) <strong>successCallback</strong> = <font color="#F06">undef</font>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> = <font color="#F06">undef</font>
         )
      </td>
   </tr>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#resume">resume</a></th>
      <td align="left">
         ( 
            function( ) <strong>successCallback</strong> = <font color="#F06">undef</font>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> = <font color="#F06">undef</font>
         )
      </td>
   </tr>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#hibernate">hibernate</a></th>
      <td align="left">
         ( 
            function( ) <strong>successCallback</strong> = <font color="#F06">undef</font>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> = <font color="#F06">undef</font>
         )
      </td>
   </tr>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#reset">reset</a></th>
      <td align="left">
         ( 
            function( ) <strong>successCallback</strong> = <font color="#F06">undef</font>,
            function( <em>message, code</em> ) <strong>failureCallback</strong> = <font color="#F06">undef</font>
         )
      </td>
   </tr>
   <tr>
      <th align="left">bool <a href="CVMWebAPI.js-Reference#close">close</a></th>
      <td align="left">
         ( 
            function( ) <strong>completedCallback</strong> = <font color="#F06">undef</font>
         )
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
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#stateName">stateName</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#ip">ip</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#ram">ram</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#disk">disk</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#version">version</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#diskURL">diskURL</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#apiURL">apiURL</a></th>
   </tr>
   <tr>
      <td align="left"><em>(read-only)</em></td>
      <td align="left">string</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#rdpURL">rdpURL</a></th>
   </tr>
   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">SessionFlags</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#flags">flags</a></th>
   </tr>
   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#executionCap">executionCap</a></th>
   </tr>
   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">bool</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#daemonControlled">daemonControlled</a></th>
   </tr>
   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#daemonMinCap">daemonMinCap</a></th>
   </tr>
   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">int</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#daemonMaxCap">daemonMaxCap</a></th>
   </tr>
   <tr>
      <td align="left"><em>(writable)</em></td>
      <td align="left">DaemonFlags</td>
      <th align="left"><a href="CVMWebAPI.js-Reference#daemonFlags">daemonFlags</a></th>
   </tr>

</table>