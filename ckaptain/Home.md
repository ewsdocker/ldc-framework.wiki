
__Preliminary Documentation__ - 2019-12-12
____  
CKaptain  
**Container Kaptain** - [Kaptain](http://kaptain.sourceforge.net/) in a Docker container.  

____  
With support for _GTK-3_ and _GTK-2_ builds.

<ul>
 <dl>

  <dt>ckaptain<br />
      ckaptain:0.1.1<br />
      ckaptain:latest</dt>
   <dd>Kaptain with <i>qt4</i> support</dd>  
  <dt>ckaptain:0.1.1-gtk3</dt>  
   <dd>Kaptain with <i>qt4</i> and <i>gtk3</i> support</dd>  
  <dt>ckaptain:0.1.1-gtk2</dt>  
   <dd>Kaptain with <i>qt4</i> and <i>gtk2</i> support</dd>  

 </dl>  
</ul>  

____  
## Table of Contents

   * [ckaptain](https://github.com/ewsdocker/ckaptain/wiki/)  
      * [Overview](https://github.com/ewsdocker/ckaptain/wiki/Home#overview)  
      * [Newest Version](https://github.com/ewsdocker/ckaptain/wiki/Home#newest-version)
      * [ckaptain Web Site](https://ewsdocker.github.io/ckaptain/)  


   * [Quick Start](https://github.com/ewsdocker/ckaptain/wiki/QuickStart)
      * [Installing ckaptain](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#installing-ckaptain)  
         * [Environment Variables](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#environment-variables)  
         * [Data Volumes](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#data-volumes)  


   * [Getting the source](https://github.com/ewsdocker/ckaptain/wiki/Getting#getting)  
      * [Getting C-Kaptain](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#getting-ckaptain)  
         * [As Git repository](https://github.com/ewsdocker/ckaptain/wiki/Getting#as-git-repository)  
         * [As tarball or zip archive](https://github.com/ewsdocker/ckaptain/wiki/Getting#as-tarball-or-zip-archive)  


   * [Building the Container](https://github.com/ewsdocker/ckaptain/wiki/Building#building-the-container) 
      * [Build arguments](https://github.com/ewsdocker/ckaptain/wiki/Building#build-arguments) 


   * [Bleeding-edge testing](https://github.com/ewsdocker/ckaptain/wiki/EdgeTesting)  
      * [Overview](https://github.com/ewsdocker/ckaptain/wiki/EdgeTesting#overview)  
      * [Installing ckaptain Edge](https://github.com/ewsdocker/ckaptain/wiki/EdgeTesting#Installing-ckaptain-edge)  


   * [Docker Tags](https://github.com/ewsdocker/ckaptain/wiki/DockerTags)  
      * [Docker Tag History](https://github.com/ewsdocker/ckaptain/wiki/DockerTags#docker-tag-history)
   

   * [License](https://github.com/ewsdocker/ckaptain/wiki/License)

____  
#### Overview  

[ckaptain](https://github.com/ewsdocker/ckaptain) is a complete re-write of [debian-kaptain](https://github.com/ewsdocker/debian-kaptain), leveraging the power of the docker build options and shell (/bin/sh) environment to create a single branch, highly optimized Dockerfile to provide 3 separate containers.  

[Kaptain](http://kaptain.sourceforge.net/) is a universal graphical front-end tool and *API* for creating dialog-based graphical user interfaces (GUIs) for non-graphical and command-line programs, without having to learn a programming language or how to embed a graphical library in an application.  

When run as a standalone front-end dialog for command-line program execution, a simple script *grammar* is used to describe possible arguments for the program and [Kaptain](http://kaptain.sourceforge.net/) produces a graphical dialog for the user to configure command line arguments. It may also be imbedded within a program to provide forms and dialog display/input. Kaptain's simplified grammar allows quick creation of simple and complex controls and form input for use within applications.  

[Kaptain](http://kaptain.sourceforge.net/) is a [Source Forge](http://sourceforge.net) project.  For further details about [Kaptain](http://kaptain.sourceforge.net/), it's capabilities, samples, links to documentation, and source code, visit the [Kaptain](http://kaptain.sourceforge.net/) development site: http://kaptain.sourceforge.net/ .  

The ckaptain Docker container installs the [Kaptain](http://kaptain.sourceforge.net/) package and configures the container for use by a calling container or host application.  The container exposes port _9000_, allowing the container to be used in _API_ (daemon) mode.  

The most straight forward use of [Kaptain](http://kaptain.sourceforge.net/) is to extend the Dockerfile from ewsdocker/ckaptain:  

    FROM ewsdocker/ckaptain:0.1.1  

then run the **kaptain** application (_/usr/bin/kaptain_) and pass the required options following the command.  


**NOTE**:  
The version of [Kaptain](http://kaptain.sourceforge.net/) used for the ckaptain container is a branch of the original version (_0.73-2_) of the source distribution from [mviereck/kaptain](https://github.com/mviereck/kaptain) at [GitHub](https://github.com), modified for use in the [mviereck/x11docker](https://github.com/mviereck/x11docker) container project.  

____  
### Newest Version  

<table>
  <thead>
    <tr>
      <th>&nbsp;Docker Tag&nbsp;</th>
      <th>&nbsp;Git Version&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=2><br>Newest Version<br><br></th>
    </tr>
    <tr>
      <th>0.1.1</b></th>
      <th>0.1.1</th>
    </tr>
    <tr>
      <th colspan=2><br>Edge<br><br></th>
    </tr>
    <tr>
      <th><b>edge</b></th>
      <th>0.1.2</th>
    </tr>
  </tbody>
</table>  


 