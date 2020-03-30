
__Preliminary Documentation__ - 2020-03-28.
____  
__ldc-framework: The LDC (Linux Docker Containers) Framework project.__  


#### Overview

The primary goal of the __LDC (Linux Docker Containers) Framework__ project is
to streamline __Docker__ container development by providing:  

<ul>

 <li>a container structure which lends itself to replication within each created container, including those used as a base for a new container;</li>

 <li>a directory structure allowing for utility libraries and scripts, a standard, expandable <i>Docker</i>-host interface, and a common internal structure for consistent, well-defined behavior of system daemons and developed applications;</li>
 
 <li><b>CKaptain</b> pop-up dialog boxes, based on <a href="http://kaptain.sourceforge.net/">Kaptain</a>, to provide 
  <ul>

   <li>form-based user interfaces for scripts and console-based applications,</li>

   <li>easily defined, form-based input of options for console-based applications;</li>
   </ul>
  </li>

 <li>framework stacks for 
  <ul>
   <li>single development languages (for example: <i>C</i>, <i>C++</i>, <i>Perl</i>, <i>PHP</i>, <i>Java</i>);</li>
   <li>multiple development languages, (for example: <i>C++</i>, <i>GTK</i> and <i>Java</i>); and</li>
   <li>individually tailored, multi-layered stacks for applications (for example: <i>LibreOffice</i>, <i>Firefox</i> and <i>Eclipse</i>);</li>
  </ul>
 </li>

 <li>;</li>

</ul>

____   
#### Framework  

<table>
 <tr>
  <td width=10px>&nbsp;</td>
  <td width=150px>&nbsp;</td>
  <td>&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3><b>ldc-core</b></td>
 </tr>
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Core</b> project is the foundational member of the <i>LDC Framework</i>, providing the core frame required to construct applications and frames.
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/core/dcore.html">dcore</a>&nbsp;</td>
  <td>&nbsp;This base frame provides a minimal console-based operating system.&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

 <tr>
  <td colspan=3><b>ldc-library</b></td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Library</b> project provides the scripts, special purpose maintenance libraries and applications, and the <i>Docker</i>-host interface structure of the <b>LDC Stack</b> project, for a standard look and feel across all <i>stack frames</i> and derivative projects.
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/ldc-library/dlibrary.html">dlibrary</a>&nbsp;</td>
  <td>&nbsp;Provides the structure and support libraries for the framework.&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

 <tr>
  <td colspan=3><b>ldc-base</b></td>
 </tr>
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Base</b> project is the foundational member of the framework, providing the base frames required to construct application and frames.
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dbase.html">dbase</a>&nbsp;</td>
  <td>Expands the console-based applications and incorporates the LDC library utility scripts and structures.&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dperl.html">dperl</a>&nbsp;</td>
  <td>Adds <b>Perl</b> support, utility scripts and applications.&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dx11-surface.html">dx11-surface</a>&nbsp;</td>
  <td>Adds audio and basic multimedia functionality for console-based (mult-user) and gui-based (single user) levels of the framework.&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dx11-base.html">dx11-base</a>&nbsp;</td>
  <td>Provides robust multimedia functionality, including a <i>Wayland</i> drawing surface, <i>Mesa</i> (OpenGL) and <i>X11</i> server/client library extensions for gui-based applications.&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dx11-dev.html">dx11-dev</a>&nbsp;</td>
  <td>Provides libraries for development of gui-based applications.&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

 <tr>
  <td colspan=3><b>ldc-stack</b></td>
 </tr>
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Stack</b> project is the foundational member of the framework, providing the base frames required to construct application and frames.
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dcc.html">dcc</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dx11-base</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dcc-x11.html">dcc-x11</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dx11-surface</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk2.html">dgtk2</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dx11-base</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk2-x11.html">dgtk2-x11</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk3.html">dgtk3</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dx11-base</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk3-x11.html">dgtk3-x11</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/djre8-x11.html">djre8-x11</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dqt4.html">dqt4</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to provide ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dqt4-x11.html">dqt4-x11</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to provide ...&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

  <tr>
  <td colspan=3><b>ldc-stack-dev</b></td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Stack-dev</b> project is .
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-dev/dcc-dev.html">dcc-dev</a>&nbsp;</td>
  <td>Extends ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-dev/dgtk3-dev.html">dgtk3-dev</a>&nbsp;</td>
  <td>Extends ...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-dev/dqt4-dev.html">dqt4-dev</a>&nbsp;</td>
  <td>Extends ...&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

  <tr>
  <td colspan=3><b>ldc-stack-apps</b></td>
 </tr>

  <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Stack-appsv</b> project is .
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dcpp-jdk13.html">dcpp-jdk13</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack-apps:djdk13-gtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dcpp-jdk13.html">dcpp-jdk13</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack-apps:djdk13-gtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dfortran-gtk2.html">dfortran-gtk2</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack-apps:djre8-gtk2</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dfortran-jdk13.html">dfortran-jdk13</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack-apps:djdk13-gtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk8-gtk2.html">djdk8-gtk2</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:dgtk2</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk13-gtk3.html">djdk13-gtk3</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:dgtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk13dev-gtk3.html">djdk13dev-gtk3</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack-dev:dgtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djs13-jdk13.html">djs13-jdk13</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:dgtk2</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djre8-gtk2.html">djre8-gtk2</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:djdk13-gtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dphp5.6-jdk13.html">dphp5.6-jdk13</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:djdk13-gtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dqt4-jdk13dev.html">dqt4-jdk13dev</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:djdk13dev-gtk3</b> to provide...&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

  <tr>
  <td colspan=3><b>ldc-dialogdialog</b></td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Dialog</b> project is .
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/dialog.html">dialog</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dbase</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/kaptain.html">kaptain</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:dqt4-x11</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/whiptail.html">whiptail</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dbase</b> to provide...&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/zenity.html">zenity</a>&nbsp;</td>
  <td>Extends the <b>ldc-stack:dgtk3-x11</b> to provide...&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

  <tr>
  <td colspan=3><b>ck-library</b></td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC CK-Library</b> project is .
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/ck-library/ck-library.html">ck-library</a>&nbsp;</td>
  <td>Extends the <b>ldc-ck-library:dqt4-x11</b> to provide...&nbsp;</td>
 </tr>

 <tr>
  <td>&nbsp;</td><td colspan=2><hr></td>
 </tr>

  <tr>
  <td colspan=3><b>ckaptain</b></td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC CKaptain</b> project is .
  </td>
 </tr>
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/ckaptain/ckaptain.html">ckaptain</a>&nbsp;</td>
  <td>Extends the <b>ldc-dialog:kaptain</b> to provide...&nbsp;</td>
 </tr>

</table>

</ul>

<hr>

<b>version 0.1.0-b1</b>  

<ul>  
features consolidation of the framework projects under a single framework project.  
</ul>  

Sketchy documentation is available in the __b1__ release.  However, the original documentation is still available in the original framework project... this will be incorporated into the __b2__ release.  

____  

<table>
 <thead>
  <tr><th>NOTE</th></tr>
 </thead>
 <tbody>
  <tr><td>The <b>ewsdocker/ldc-framework/ldc-core</b> documentation has moved to the <a href="https://github.com/ewsdocker/ldc-framework/wiki/ldc-core">LDC Framework Wiki Core Project</a>.  The documentation on this page is no longer being maintained. </td>
  </tr>
 </tbody>
</table>  

____  
