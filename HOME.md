
<b>Preliminary Documentation</b> - 2020-04-02.
<hr>
<b><u>ldc-framework: The LDC (Linux Docker Containers) Framework project.</u></b>
<br>

<br>
<span style="color:blue;font-size:20px;font-weight:bold;text-decoration:none;">Overview</span>

The primary goal of the <b>LDC (Linux Docker Containers) Framework</b> project is to streamline <i>Docker</i> container development by providing:  

<ul>

 <li>a container structure which lends itself to replication within each created container, including those used as a base for a new container;</li>

 <br>
 
 <li>a directory structure allowing for utility libraries and scripts, a standard, expandable <i>Docker</i>-host interface, and a common internal structure for consistent, well-defined behavior of system daemons and developed applications;</li>
 
 <br>
 
 <li><i><a href="http://kaptain.sourceforge.net/">Kaptain</a></i>, <i>Dialog</i>, <i>Whiptail</i> and <i>Zenity</i> to provide simple dialog boxes;</li>
 
<br>

 <li><i>CKaptain</i> pop-up dialog boxes, based on <i><a href="http://kaptain.sourceforge.net/">Kaptain</a></i>, to provide 
  <ul>
   <br>
   <li>form-based user interfaces for scripts and console-based applications,</li>
   <br>
   <li>easily defined, form-based input of options for console-based applications;</li>
  </ul>
 </li>

 <br>
 <li>framework stacks for 

  <ul>
   <br>
   <li>single development languages (for example: <i>C</i>, <i>C++</i>, <i>Perl</i>, <i>PHP</i>, <i>Java</i>);</li>
   <br>
   <li>multiple development languages, (for example: <i>C++</i>, <i>GTK</i>, <i>Java</i>); and</li>
   <br>
   <li>individually tailored, multi-layered stacks for applications (for example: <i>LibreOffice</i>, <i>Firefox</i>, <i>Eclipse</i>).</li>
  </ul>

 </li>

 </ul>

<!-- --------------------------------- -->
<!--          Framework                -->
<!-- --------------------------------- -->

<span style="color:blue;font-size:20px;font-weight:bold;text-decoration:none;">Framework</span>  

The LDC Framework is constructed using multiple levels of <i>construction blocks</i>, or frames:

<ul>
<table>
 <tr>
  <td width=10px>&nbsp;</td>
  <td width=150px>&nbsp;</td>
  <td>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--           ldc-core                -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/core/ldc-core.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-core</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Core</b> project is the foundational member of the LDC framework, providing the core frame required to construct new applications and frames.
  </td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--             dcore                 -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/core/dcore.html">dcore</a>&nbsp;</td>
  <td>&nbsp;This base frame provides a minimal console-based operating system.&nbsp;</td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--          ldc-library              -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/library/ldc-library.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-library</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Library</b> project provides the scripts, special purpose maintenance libraries and applications, and the <i>Docker</i>-host interface structure, for a standard look and feel across all stack frames and derivative projects.
  </td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--            dlibrary               -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/ldc-library/dlibrary.html">dlibrary</a>&nbsp;</td>
  <td>&nbsp;Provides the structure and support libraries for the framework.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--           ldc-base                -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/base/ldc-base.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-base</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Base</b> project is the second layer in the framework, providing the base frames required to construct additional applications and frames.
  </td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--             dbase                 -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dbase.html">dbase</a>&nbsp;</td>
  <td>Expands the console-based applications and incorporates the LDC library utility scripts and structures.&nbsp;</td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--             dperl                 -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dperl.html">dperl</a>&nbsp;</td>
  <td>Adds support for utility scripts and applications written in the <b>Perl</b> language.&nbsp;</td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--           dx11-base               -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dx11-base.html">dx11-base</a>&nbsp;</td>
  <td>Adds audio and basic multimedia functionality for console-based (mult-user) and gui-based (single user) levels of the framework.&nbsp;</td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          dx11-surface             -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dx11-surface.html">dx11-surface</a>&nbsp;</td>
  <td>Extends <i>dx11-base</i> to provide robust multimedia functionality, including a <i>Wayland</i> drawing surface, <i>Mesa</i> (OpenGL) and <i>X11</i> server/client library extensions for gui-based applications.&nbsp;</td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--           dx11-dev                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/base/dx11-dev.html">dx11-dev</a>&nbsp;</td>
  <td>Extends <i>dx11-base</i> to provide libraries for development of gui-based applications.&nbsp;</td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--           ldc-stack               -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/stack/ldc-stack.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-stack</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Stack</b> project provides additional pre-defined frames required to construct new applications and frames.
  </td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--             dcc                   -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dcc.html">dcc</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dx11-base</b> to add support for applications requiring <i>gcc</i> and <i>g++</i> run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--           dcc-x11                 -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dcc-x11.html">dcc-x11</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dx11-surface</b> to add support for robust multimedia applications requiring <i>gcc</i> and <i>g++</i> run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--            dgtk2                  -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk2.html">dgtk2</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dx11-base</b> to add support for applications requiring <i>gtk2</i>run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          dgtk2-x11                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk2-x11.html">dgtk2-x11</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dx11-surface</b> to add support for robust multimedia applications requiring <i>gtk2</i> run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--            dgtk3                  -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk3.html">dgtk3</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dcc-x11</b> to add support for applications requiring <i>gtk3</i> run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          dgtk3-x11                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dgtk3-x11.html">dgtk3-x11</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dx11-surface</b> to add support for robust multimedia applications requiring <i>gtk3</i> run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--          djre8-x11                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/djre8-x11.html">djre8-x11</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dcc-x11</b> to add support for robust multimedia applications requiring the java-8 run-time library.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--           dqt4-x11                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dqt4.html">dqt4</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to add support for applications requiring <i>Qt4</i> run-time libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--           dqt4-x11                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack/dqt4-x11.html">dqt4-x11</a>&nbsp;</td>
  <td>Extends the <b>ldc-base:dcc-x11</b> to add support for robust multimedia applications requiring the <i>Qt4</i> run-time library.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--        ldc-stack-dev              -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/stack-dev/ldc-stack-dev.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-stack-dev</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Stack-dev</b> project contains framework stacks designed for applications requiring development libraries.
  </td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--           dcc-dev                 -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-dev/dcc-dev.html">dcc-dev</a>&nbsp;</td>
  <td>Extends <b>ldc-base:dcc-x11</b> to add support libraries for development of gui-based robust multimedia applications using the <i>gcc</i> and <i>g++</i> libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          dgtk3-dev                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-dev/dgtk3-dev.html">dgtk3-dev</a>&nbsp;</td>
  <td>Extends <b>ldc-stack-dev:dcc-dev</b> to add support libraries for development of gui-based robust multimedia applications using the <i>gtk3</i> library.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          dqt4-dev                 -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-dev/dqt4-dev.html">dqt4-dev</a>&nbsp;</td>
  <td>Extends <b>ldc-stack-dev:dgtk3-dev</b> to add support libraries for development of gui-based robust multimedia applications using the <i>Qt4</i> library.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--        ldc-stack-apps             -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><b><a href="https://ewsdocker.github.io/ldc-framework/stack-apps/ldc-stack-apps.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-stack-apps</a></b></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

  <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Stack-apps</b> project contains framework stacks designed for specific applications and are usually derived from more basic frames in <i>ldc-stack</i>, <i>ldc-stack-dev</i> and <i>ldc-stack-apps</i>.
  </td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          dcpp-jdk13               -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dcpp-jdk13.html">dcpp-jdk13</a>&nbsp;</td>
  <td>Extends <i>ldc-stack-apps:djdk13-gtk3</i> to provide using the <i>gcc</i> and <i>g++</i> libraries.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--          djdk13-gtk3              -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk13-gtk3.html">djdk13-gtk3</a>&nbsp;</td>
  <td>Extends <i>ldc-stack-apps:djdk13-gtk3</i> to provide support libraries for development of gui-based robust multimedia applications using <i>GTK-3</i> for <i>Java Development Kit 13</i> graphics.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--         dfortran-gtk2             -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dfortran-gtk2.html">dfortran-gtk2</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>GTK-2</i> with <i>Fortran</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--         dfortran-jdk13            -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dfortran-jdk13.html">dfortran-jdk13</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>GTK-3</i> and <i>Java Development Kit 13</i> with <i>Fortran</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--           djre8-gtk2              -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djre8-gtk2.html">djre8-gtk2</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>Java Run-time Environment 8</i> and <i>GTK-2</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--           djdk8-gtk2              -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk8-gtk2.html">djdk8-gtk2</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>Java Development Kit 8</i> and <i>GTK-2</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--           djdk13-gtk3             -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk13-gtk3.html">djdk13-gtk3</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>Java Development Kit 13</i> and <i>GTK-3</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--         djdk13dev-gtk3            -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djdk13dev-gtk3.html">djdk13dev-gtk3</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>Java Development Kit 13</i> and <i>GTK-3 Development</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--          djs13-jdk13              -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/djs13-jdk13.html">djs13-jdk13</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>JavaScript 13</i> and <i>Java Development Kit 13</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--          dphp5.6-jdk13            -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dphp5.6-jdk13.html">dphp5.6-jdk13</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>PHP 5.6</i> and <i>Java Development Kit 13</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <!-- --------------------------------- -->
 <!--          dqt4-jdk13dev            -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/stack-apps/dqt4-jdk13dev.html">dqt4-jdk13dev</a>&nbsp;</td>
  <td>Provides support libraries for development of robust multimedia applications using <i>Qt-4</i> and <i>Java Development Kit 13</i>.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--          ldc-dialog               -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/dialog/ldc-dialog.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ldc-dialog</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>
 
 <tr valign="top">
  <td>&nbsp;</td>
  <td colspan=2>
   The <b>LDC Dialog</b> project provides several methods of displaying dialog boxes from shell scripts.
  </td>
 </tr>
 
 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--             dialog                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/dialog.html">dialog</a>&nbsp;</td>
  <td>Extends <i>ldc-base:dbase</i> to provide a method of displaying several different types of dialog boxes from shell scripts.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--            kaptain                -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/kaptain.html">kaptain</a>&nbsp;</td>
  <td>Kaptain provides a simple and efficient tool for creating dialog-based interfaces for command line programs.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--            whiptail               -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/whiptail.html">whiptail</a>&nbsp;</td>
  <td>Displays user-friendly dialog boxes from shell scripts.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

 <!-- --------------------------------- -->
 <!--           zenity                  -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/dialog/zenity.html">zenity</a>&nbsp;</td>
  <td>Zenity displays GTK+ dialogs from shell scripts.&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--        ldc-ck-library             -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/ck-library/ldc-ck-library.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ck-library</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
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

 <!-- --------------------------------- -->
 <!--           ck-library              -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/ck-library/ck-library.html">ck-library</a>&nbsp;</td>
  <td>Extends <i>ldc-stack:dqt4-x11</i> to provide...&nbsp;</td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
 </tr>

<!-- --------------------------------- -->
<!--          ldc-ckaptain             -->
<!-- --------------------------------- -->
 <tr>
  <td colspan=3><a href="https://ewsdocker.github.io/ldc-framework/ckaptain/ldc-ck-ckaptain.html" style="font-size:18px;font-weight:bold;text-decoration:none;">ckaptain</a></td>
 </tr>

 <tr>
  <td colspan=3>&nbsp;</td>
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

 <!-- --------------------------------- -->
 <!--            ckaptain               -->
 <!-- --------------------------------- -->

 <tr valign="top">
  <td>&nbsp;</td>
  <td>&nbsp;<a href="https://ewsdocker.github.io/ldc-framework/ckaptain/ckaptain.html">ckaptain</a>&nbsp;</td>
  <td>Extends the <i>ldc-dialog:kaptain</i> to provide...&nbsp;</td>
 </tr>

</table>
</ul>

<!-- --------------------------------- -->

<hr>

<u><font size="5" color="blue">Version 0.1.0-b1</font></u>  

<ul>  
features consolidation of the framework projects under a single framework project.  
</ul>  

Sketchy documentation is available in the <b>b1</b> release.  However, the original documentation is still available in the original framework project... this will be incorporated into the <b>b2</b> release.  
<br>
<hr>  

<table>
 <thead>
  <tr><th><font size="4" color="red">NOTE</font></th></tr>
 </thead>
 <tbody>
  <tr>
   <td>The <b>ewsdocker/ldc-framework/ldc-core</b> documentation has moved to the <a href="https://github.com/ewsdocker/ldc-framework/wiki/ldc-core">LDC Framework Wiki Project</a>.  The documentation on this page is no longer being maintained. 
   </td>
  </tr>
 </tbody>
</table>  
</ul>

<br>
<hr>
<br>
<br>
