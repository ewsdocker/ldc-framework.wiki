
__Preliminary Documentation__ - 2019-10-29
____  
__LDC Framework - Release Tags__  

____  

The _LDC Framework_ enforces a standardized container naming protocol on all containers.  

The _Release Tag_ is appended to the end of the <b>LDC Project</b> name, and has the following general format:  

<ul>  
  <b>-[MajorVersion].[MinorVersion].[ReleaseNumber]-[ReleaseModifier]</b>  
</ul>  


<ul>
<table border=0>
  <thead>
    <tr>
      <th>&nbsp;Release Tag&nbsp;</th>  
      <th>&nbsp;Major&nbsp;<br>&nbsp;Version&nbsp;</th>
      <th>&nbsp;Minor&nbsp;<br>&nbsp;Version&nbsp;</th>
      <th>&nbsp;Release&nbsp;<br>&nbsp;Number&nbsp;</th>
      <th>&nbsp;Release&nbsp;<br>&nbsp;Modifier&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>&nbsp;-0.1.0-b1&nbsp;</th>  
      <th>0</th>
      <th>1</th>
      <th>0</th>
      <th>-b1</th>
    </tr>
    <tr>
      <th>&nbsp;-0.1.0&nbsp;</th>  
      <th>0</th>
      <th>1</th>
      <th>0</th>
      <th></th>
    </tr>
    <tr>
      <th>&nbsp;-0.1.0-1&nbsp;</th>  
      <th>0</th>
      <th>1</th>
      <th>0</th>
      <th>-1</th>
    </tr>
  </tbody>
</table>  
  
<dl>  
 <dt>Major Version</dt>  
 <dd>  
  The <i>Major Version</i> of the <i>Release Tag</i> is preceeded by a "<b>-</b>" character, and is incremented when there is 
  <ol>  
   <li>a major change to the <i>Docker</i> implementation;</li>  
   <li>a major change to the underlying operating system implementation;
   </li>  
   <li>a structural change to the <i>LDC Library</i> is made; or</li>  
   <li>a <i>LDC Framework</i>-wide re-design occurs.</li>  
  </ol>  
 </dd>  
  
 <dt>Minor Version</dt>  
 <dd>  
 The <i>Minor Version</i>  
 <ol>  
  <li>will be reset to zero (0) when <i>Major Version</i> changes;</li>  
  <li>may be changed when a new or major feature is being implemented;</li>  
  <li>may be changed when a structural change to the <i>LDC Library</i> is made; or</li>
  <li>a minor change to the <i>Operating System</i> or <i>Docker</i> Application.</li>  
 </ol>  

 </dd>  
  
 <dt>Release Number</dt>  
 <dd>  
 The <i>Release Number</i>  
 <ol>  
  <li>will be reset to zero (0) when the <i>Minor Version</i> changes;</li>  
  <li>may be incremented if a new or minor feature is being implemented; or</li> 
  <li>may be incremented if an <i>Operating System</i> is upgraded (no os version change).</li>  
 </ol>  

 </dd>  
 
 <dt>Release Modifier</dt>  
 <dd>  
 The <i>Release Modifier</i> is preceeded by a "<b>-</b>" character, and  
  <ul>  
   <li>assigned "-b1" (beta 1) when the <i>Release Number</i> changes;</li>  
   <li>incremented with each beta release;</li>  
   <li>assigned empty ("") upon first non-beta release (assumed 0); and</li>  
   <li>incremented (-1, -2, ...) for each non-beta release.</li>  
  </ul>  
 </dd>  
  
</dl>
</ul>  

____  
