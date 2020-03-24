
__Preliminary Documentation__ - 2019-12-12
____  
__ldc-base: The LDC (Linux Docker Container) Base Framework project.__  
____  
#### Table of Contents   
__[ldc-base](#overview)__  
 [Docker Image](https://hub.docker.com/r/ewsdocker/ldc-base)  
 [GitHub Source](https://github.com/ewsdocker/ldc-base)  
 [License](https://github.com/ewsdocker/ldc-framework/wiki/License)  

__[ldc-base:dbase](https://github.com/ewsdocker/ldc-base/wiki/Base)__  
 [Installation](https://github.com/ewsdocker/ldc-base/wiki/BaseStart)  

__[ldc-base:dgui](https://github.com/ewsdocker/ldc-base/wiki/Gui)__  
 [Installation](https://github.com/ewsdocker/ldc-base/wiki/GuiStart)  

____  
<a name="overview"></a><b><u>Overview</u></b>  

The __LDC Base__ project contains the base members of the *LDC Framework*, providing the foundation *LDC Frame*s required to construct new LDC frames and applications.  

<ul>
  <dl>  
    <dt><b><a href="https://github.com/ewsdocker/ldc-base/wiki/Base">ldc-base:dbase</a></b></dt>  
      <dd>
        <b>ldc-base:dbase</b> extends the <b>ldc-core:dcore</b> <i>LDC Frame</i> by
        incorporating the utilities and structures in the 
        latest version of the <i>LDC Library</i>, from 
        <a href="https://github.com/ewsdocker/ldc-library">ldc-library:dlibrary</a>, 
        forming the "base" block of the <i>LDC Frame</i> foundation.
      </dd>  
    <dt><b><a href="https://github.com/ewsdocker/ldc-base/wiki/GUI">ldc-base:dgui</a></b></dt>  
      <dd>
        <b>ldc-base:dgui</b> extends the <b>ldc-base:dbase</b> <i>LDC Frame</i> 
        by adding some common libraries, systems and applications required to 
        provide a base-level <b>G</b>raphical <b>U</b>ser <b>I</b>nterface 
        (<b>GUI</b>) frame stack.
      </dd>  
  </dl>  
</ul>  

<table>
 <thead>
  <tr><th>NOTE</th></tr>
 </thead>
 <tbody>
  <tr><td><b>ewsdocker/ldc-base</b> is designed to be used on a Linux system configured to support <b>Docker</b> <i>user namespace</i>s, or <i>userns</i>.  Refer to <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview">ewsdocker Containers and Docker User Namespaces</a> for an overview and additional information.</td>
  </tr>
 </tbody>
</table>  

