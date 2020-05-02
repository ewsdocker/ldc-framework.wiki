## Quick Start
The information on this page has been designed to get the ckaptain container installed as quickly as possible.  

   * **Table of Contents**
      * [Installing ckaptain](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#installing-ckaptain)  
         * [Environment Variables](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#environment-variables)  
         * [Data Volumes](https://github.com/ewsdocker/ckaptain/wiki/QuickStart#data-volumes)  


____  
### Installing ckaptain  

<ul>

    docker run --rm \
               -it \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/ckaptain-0.1.1:/root \
               --name=ckaptain-0.1.1 \
           ewsdocker/ckaptain:0.1.1 lms-setup  

</ul>

#### Environment Variables  
The following table shows the setting of container value(s):  

<ul>
<table>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td valign="top">&nbsp;<b>LMS_BASE</b>&nbsp;</td>
   <td>&nbsp;set to same value as the /usrlocal volume&nbsp;</td>
  </tr>
<!--
  <tr>
   <td valign="top">&nbsp;<b>LMSBUILD_VERSION</b>&nbsp;</td>
   <td>&nbsp;(<b>OPTIONAL</b>)<br>
       &nbsp;&nbsp;set to custom version (e.g. - latest)<br>
       &nbsp;&nbsp;(used only for <b>lms-setup</b>)&nbsp;&nbsp;</td>
  </tr>
-->
 </tbody>
</table>
</ul>  

#### Data Volumes  
Assuming the values shown above, the following table shows the mapping of the _docker host directories_ to the corresponding _container volumes_:

<ul>
<table>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Description</th>
   <th>Host Directory</th>
  </tr>
 </thead>
 <tbody>
 
  <tr>
   <td valign=top>/conf</td>
   <td>Location of the ewsdocker persistent configuration files on the docker host.
   <td valign=top>~/.config/docker</td>
  </tr>
  
  <tr>
   <td valign=top>/root</td>
   <td>Location of the ckaptain persistent configuration files on the docker host.</td>
   <td valign=top>~/.config/docker/ckaptain-latest
  </tr>
  
  <tr>
   <td valign=top>/userbin</td>
   <td>Storage for user-defined scripts.</td>
   <td valign=top>~/bin</td>
  </tr>
  
  <tr>
   <td valign=top>/usrlocal</td>
   <td>Defines the path to the user's <i>local</i> folder. This defines where the
       the standard folder <i>/usr/local</i> in the container is located on the
       docker host.</td>
   <td valign=top>~/.local</td>
  </tr>
  
 </tbody>
</table>
</ul>  

____  
