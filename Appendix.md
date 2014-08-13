This page contains some common information for the javascript interface.

## Error codes
Most of the functions return a number. If the value is less than zero, an error has occurred. Here is a short list of 
the errors that can occur.

<table>
  <tr>
  	<th>Return Value</th>
	<th>Description</th>
  </tr>
  <tr><td>1</td><td>Successfuly scheduled (status not known yet)</td></tr>
  <tr><td>0</td><td>No error</td></tr>
  <tr><td>-1</td><td>Creation Error</td></tr>
  <tr><td>-2</td><td>Modification Error</td></tr>
  <tr><td>-3</td><td>Control Error</td></tr>
  <tr><td>-4</td><td>Deletion Error</td></tr>
  <tr><td>-5</td><td>Query Error</td></tr>
  <tr><td>-6</td><td>I/O Error</td></tr>
  <tr><td>-7</td><td>External library / server error</td></tr>
  <tr><td>-8</td><td>Not a valid operation for the current state</td></tr>
  <tr><td>-9</td><td>Not found</td></tr>
  <tr><td>-10</td><td>Not allowed</td></tr>
  <tr><td>-11</td><td>Not supported</td></tr>
  <tr><td>-12</td><td>Not validated</td></tr>
  <tr><td>-13</td><td>Not trusted</td></tr>
  <tr><td>-20</td><td>Password denied</td></tr>
  <tr><td>-99</td><td>Invalid usage</td></tr>
  <tr><td>-100</td><td>Function is not implemented</td></tr>
</table>

## Session state codes

The following table contains the meaning of the value of the <strong>session.state</strong> property. This property is also passed as a first argument to the <strong>statechanged</strong> event.

<table>
  <tr>
  	<th>0</th>
        <td>SS_MISSING</td>
        <td>There is no Hypervisor reflection for this session.</td>
  </tr>
  <tr>
  	<th>1</th>
        <td>SS_AVAILABLE</td>
        <td>(Internal use)</td>
  </tr>
  <tr>
  	<th>2</th>
        <td>SS_POWEROFF</td>
        <td>The Virtual Machine is powered off.</td>
  </tr>
  <tr>
  	<th>3</th>
        <td>SS_SAVED</td>
        <td>The Virtual Machine is saved.</td>
  </tr>
  <tr>
  	<th>4</th>
        <td>SS_PAUSED</td>
        <td>The Virtual Machine is paused.</td>
  </tr>
  <tr>
  	<th>5</th>
        <td>SS_RUNNING</td>
        <td>The Virtual Machine is running.</td>
  </tr>
</table>

## Virtual machine creation flags

The following table contains the recognized bit flags for the property <em>flags</em> of the object passed to <strong>session.open({ .. });</strong>. This property is a bit mask, therefore if you want multiple values you have to <em>or</em> them using the <strong>|</strong> operator:

```javascript
{
   flags: 1 | 4 | 8
}
```

<table>
  <tr>
  	<th width="20">Bit</th>
  	<th width="100">Hex value</th>
  	<th width="200">Name</th>
  	<th>Description</th>
  </tr>
  <tr>
  	<th>1</th>
  	<th>0x0001</th>
        <td>HVF_SYSTEM_64BIT</td>
        <td>Create an 64-bit Virtual Machine. If not specified, a 32-bit machine will be created.</td>
  </tr>
  <tr>
  	<th>2</th>
  	<th>0x0002</th>
        <td>HVF_DEPLOYMENT_HDD</td>
        <td>Use hard-disk image deployment instead of bootable CD-ROM approach. If this bit is specified, the system expects the user to point to a URL from which to download a bootable, compressed VDI image.</td>
  </tr>
  <tr>
  	<th>3</th>
  	<th>0x0004</th>
        <td>HVF_GUEST_ADDITIONS</td>
        <td>If this bit is specified, an additional CD-ROM device will be created, with the VirtualBox guest additions disk mounted.</td>
  </tr>
  <tr>
  	<th>4</th>
  	<th>0x0008</th>
        <td>HVF_FLOPPY_IO</td>
        <td>If this bit is specified, the <em>user data</em> passed on the <strong>session.start()</strong> function will be exposed to the VM using the FloppyIO API instead of the contextualization CD-ROM API.</td>
  </tr>
  <tr>
  	<th>5</th>
  	<th>0x0010</th>
        <td>HVF_HEAFUL</td>
        <td>Start the virtual machine in <em>Headful</em> mode (Display VM GUI) instead of headless (default).</td>
  </tr>
  <tr>
  	<th>6</th>
  	<th>0x0020</th>
        <td>HVF_GUI</td>
        <td>Enable flags specific to headful/GUI mode (for example Drag-n-drop, Clipboard sharing etc.).</td>
  </tr>
<tr>
  	<th>7</th>
  	<th>0x0040</th>
        <td>HVF_DUAL_NIC</td>
        <td>Use secondary adapter instead of creating a NAT rule on the first one.</td>
  </tr>
</table>