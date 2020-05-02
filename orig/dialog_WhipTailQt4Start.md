
__Preliminary Documentation__ - 2019-11-18
____  
__ldc-dialog: The LDC (Linux Docker Container) Dialog Development project.__  
____  

<a name="install"></a><b>Installing ldc-dialog:dwhiptail-qt4</b>

The following scripts will download the selected ldc-dialog:dwhiptail-qt4 image, create a container, setup and populate the directory structures, and create the run-time scripts.  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the <i>dwhiptail-qt4</i> container</a>, below).  

<dl>
 <dt>ldc-dialog:dwhiptail-qt4-0.1.0-b1</dt>
 <dd>
  
    docker run \
      -d \
      --rm \
      \
      -e LMS_BASE="${HOME}/.local" \
      -e LMS_HOME="${HOME}" \
      -e LMS_CONF="${HOME}/.config" \
      \
      -v ${HOME}/bin:/userbin \
      -v ${HOME}/.local:/usrlocal \
      -v ${HOME}/.config/docker:/conf \
      -v ${HOME}/.config/docker/ldc-dialog-dwhiptail-qt4-0.1.0:/root \
      -v ${HOME}/.config/docker/ldc-dialog-dwhiptail-qt4-0.1.0/workspace:/workspace \
      \
      --name=ldc-dialog-dwhiptail-qt4-0.1.0-b1 \
    ewsdocker/ldc-dialog:dwhiptail-qt4-0.1.0-b1  

    docker stop ldc-dialog-dwhiptail-qt4-0.1.0-b1  

 <dl>
  <dt><a name="tests"></a>Simple test</dt>
  <dd>
   <ol>
    <li>Copy the docker command above (<a href="#install">Installing ldc-dialog:dwhiptail-qt4</a>) and paste it into a docker host command line to create a temporary docker container named <i>ldc-dialog-dwhiptail-qt4-0.1.0-b1</i>.</li>  
    <li>From the host command line, enter the following command to connect to the running daemon and run the internal <i>bash</i> command:

    docker exec -it ldc-dialog-dwhiptail-qt4-0.1.0 bash

  </li>
  <li>From the container console, enter the <b>exit</b> command, and the container should exit.  
  </li>
  <li>  
   Stop the daemon:  

    docker stop ldc-dialog-dwhiptail-qt4-0.1.0-b1  

  </li>  
  </dd>  
 </dl>  

</dl>  

______  
<a name="mapping"></a><b>Mapping docker host resources to the <i>dwhiptail-qt4</i> container</b>  

Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;/userbin&nbsp;</th>
   <td>~/bin</td>
  </tr>
  <tr>
   <th>&nbsp;/usrlocal&nbsp;</th>
   <td>~/.local</td>
  </tr>
  <tr>
   <th>&nbsp;/conf&nbsp;</th>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <th>&nbsp;/root&nbsp;</th>
   <td>~/.config/docker/ldc-dialog-dwhiptail-qt4-0.1.0</td>
  </tr>
  <tr>
   <th>&nbsp;/workspace&nbsp;</th>
   <td>~/.config/docker/ldc-dialog-dwhiptail-qt4-0.1.0/workspace</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;LMS_BASE&nbsp;</th>
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>
  <tr>
   <th>&nbsp;LMS_CONF&nbsp;</th>
   <td>set to ${HOME}/.config</td>
  </tr>
  <tr>
   <th>&nbsp;LMS_HOME&nbsp;</th>
   <td>${HOME}</td>
  </tr>
 </tbody>
</table>
</ul>  

<table>
 <thead>
  <tr><th>NOTE</td=h></tr>
 </thead>
 <tbody>
 <tr>
  <td>
   Any of the variables listed in <a href="https://github.com/ewsdocker/ldc-framework/wiki/FrameworkDockerfile#runvars">Dockerfile Variables</a> can also be specified in the <i>docker run</i> command.  
  </td>
 </tr>
 </tbody>
</table>  
