1. [Configuration Parameters](VMCP-Reference#configuration-parameters)
2. [userData Templates](VMCP-Reference#userdata-templates)

When you are requesting a new Virtual Machine you have to specify a URL where the plugin can find the configuration parameters that describe the structure and the functionality of the instance. This URL is called **VM Configuration Point (VMCP)**.

The document itself is a JSON file that describes the session information. For example:

```json
{
    "name": "MyAwesomeVM",
    "secret": "mg041na39123",
    "vcpus": 1,
    "memory": 512,
    "cernvmVersion": "1.18-2",
    "flags": 8,
    "userData": "[amiconfig]\nplugins=cernvm\n[cernvm]\nusers=user:users;password",
    "signature": "01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b"
}
```

For security purposes, these information must be signed with your private key. For details on how to calculate the signature check the [[Calculating VMCP Signature]] document.

When the *CernVM Web API Plugin* requests the VMCP URL it always appends the following parameters:

<table>
    <tr>
        <th>cvm_salt</th>
        <td>A random string used by the signature calculation algorithm.</td>
    </tr>
    <tr>
        <th>cvm_hostid</th>
        <td>A random string, unique for every user and for every domain, useful for calculating secrets.</td>
    </tr>
</table>

For example, when you request:
```javascript
core.requestSession("https://example.com/vmcp.php?vm=1123", success_callback, failure_callback );
```

The plugin will append the other two parameters, eventually requesting:

    https://example.com/vmcp.php?vm=1123&cvm_salt=a8h4f9v7h4w7242iuyaf&cvm_hostid=adc83b19e793491b1c6ea0fd8b46cd9f32e592fc

## Configuration parameters

The following VMCP parameters are handled by the plugin:

<table>
    <tr>
        <th width="160">Parameter</th>
        <th width="100">Type</th>
        <th width="120">Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="right">name</th>
        <td>string</td>
        <td><em>(Required)</em></td>
        <td>The name of the Virtual Machine.</td>
    </tr>
    <tr>
        <th align="right">secret</th>
        <td>string</td>
        <td><em>(Required)</em></td>
        <td>A secret key used to resume a previously started session.</td>
    </tr>
    <tr>
        <th align="right">signature</th>
        <td>string</td>
        <td><em>(Required)</em></td>
        <td>A SHA256 value that will be used to validate the authenticity of the data. Check the [[Calculating VMCP Signature]] document for more details about this value.</td>
    </tr>
    <tr>
        <th align="right">cpus</th>
        <td>integer</td>
        <td>1</td>
        <td>The number of virtual CPUs to allocate to the new VM.</td>
    </tr>
    <tr>
        <th align="right">memory</th>
        <td>integer</td>
        <td>256</td>
        <td>The ammount of RAM (in MB) to allocate for the VM.</td>
    </tr>
    <tr>
        <th align="right">disk</th>
        <td>integer</td>
        <td>1024</td>
        <td>The size of the scratch disk (in MB) to allocate for the VM.</td>
    </tr>
    <tr>
        <th align="right">cernvmVersion</th>
        <td>string</td>
        <td>"1.17-8"</td>
        <td>The version of CernVM-Micro to use as the base operating system.</td>
    </tr>
    <tr>
        <th align="right">cernvmFlavor</th>
        <td>string</td>
        <td>"prod"</td>
        <td>The flavor of CernVM-Micro to use as the base operating system.</td>
    </tr>
    <tr>
        <th align="right">diskURL</th>
        <td>string</td>
        <td>""</td>
        <td>A URL from which to download the root disk image for the VM. The image <strong>must</strong> be a gzipped VDI disk image. (If this parameter is specified the *cernvmVersion*, *cernvmFlavor* will be ignored.).</td>
    </tr>
    <tr>
        <th align="right">diskChecksum</th>
        <td>string</td>
        <td>""</td>
        <td>A SHA256 checksum of the file in <em>diskURL</em>. This parameter MUST be supplied along with the diskURL in order to validate the integrity of the file.</td>
    </tr>
    <tr>
        <th align="right">userData</th>
        <td>string</td>
        <td>""</td>
        <td>The default <em>userData</em> to pass to the newly created Virtual Machine.</td>
    </tr>
    <tr>
        <th align="right">flags</th>
        <td>integer</td>
        <td>0</td>
        <td>A bit mask of flags for the newly created VM. Check the <a href="Appendix#virtual-machine-creation-flags">Virtual Machine Creation Flags</a> for the accepted values.</td>
    </tr>
    <tr>
        <th align="right">apiPort</th>
        <td>integer</td>
        <td>80</td>
        <td>The port in the VM that the plugin will use as for API. The API URL will be calculate like this http://<em>VM_IP</em>:<em>API_Port</em>/.</td>
    </tr>
    <tr>
        <th align="right">executionCap</th>
        <td>integer</td>
        <td>100</td>
        <td>The default execution cap for the VM.</td>
    </tr>
    <tr>
        <th align="right">canOverride</th>
        <td>string</td>
        <td>""</td>
        <td>A comma-separated list of VMCP parameters that are allowed to be overridden by javascript.</td>
    </tr>
    <tr>
        <th align="right">daemonControlled</th>
        <td>boolean</td>
        <td>false</td>
        <td>If set to <em>1</em>, the instance will be controlled by the idle daemon.</td>
    </tr>
    <tr>
        <th align="right">daemonMinCap</th>
        <td>integer</td>
        <td>0 (%)</td>
        <td>When daemonControlled is <em>true</em>, this variable defines the the minimum capping of the VM. If this value is <strong>0</strong> the VM will be paused/suspended. This cap value is set when the user is using his computer.</td>
    </tr>
    <tr>
        <th align="right">daemonMaxCap</th>
        <td>integer</td>
        <td>100 (%)</td>
        <td>When daemonControlled is <em>true</em>, this variable defines the the maximum capping of the VM. This cap value is set when the computer is idle.</td>
    </tr>
    <tr>
        <th align="right">daemonFlags</th>
        <td>integer</td>
        <td>0</td>
        <td>A bit mask of flags for the idle daemon. Check the <a href="Appendix#daemon-flags">Daemon Flags</a> for the accepted values.</td>
    </tr>

</table>

## userData Templates

It is possible to include macro variables to the userData. The values for those macros can be specified via the **start({ })** function. 

Each macro follows the following syntax:

    ${variable_name[:default]}

For example, here are some contextualization information that allows the user to specify his own username and password. If not specified, the default user will be 'user' with no password.

    [amiconfig]
    plugins=cernvm
    
    [cernvm]
    users=${username:user}:users:${password}

You can then specify the values from javascript:

```javascript
session.start({
   'username': 'john',
   'password': 'secret'
});
```