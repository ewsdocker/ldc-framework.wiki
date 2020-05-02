
__Preliminary Documentation__ - 2019-10-29
____  
<a name="framework-vars"></a><b>LDC Framework - Dockerfile Variables</b>  

The _LDC Framework_ requires that all _LDC Project_ Dockerfiles provide the following build arguments, mapped to the indicated environment variables,  in order to properly control start-up scripts, to create <i>LDC Library</i> scripts, and for application templates to work properly.  
  
  A sample Dockerfile can be copied from
  
    /usrlocal/share/lms/Dockerfile.framework  
  
  in the LDC Framework after installation, or after
  
    pull ewsdocker/ldc-framework:sample-dockerfile

____  
<a name="buildvars"></a><b><i>docker build</i> variables</b>  
<ul>
<table border=0>
  <thead>
    <tr>
      <th>&nbsp;Build&nbsp;<br>&nbsp;Environment&nbsp;</th>  
      <th>&nbsp;Run&nbsp;<br>&nbsp;Environment&nbsp;</th>
      <th>&nbsp;Usage&nbsp;</th>
      <th>&nbsp;Default&nbsp;<br>&nbsp;Value&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BUILD_BASE</td>  
      <td>LMS_BASE</td>
      <td>Path to the directory structure base</td>
      <td>/usr/local</td>
    </tr>
    <tr>
      <td>BUILD_DAEMON</td>  
      <td>LMS_DAEMON</td>
      <td>0=application, 1=daemon (service)</td>
      <td>0</td>
    </tr>
    <tr>
      <td>BUILD_EXT_MOD</td>  
      <td>LMS_VERS_MOD</td>
      <td>Release Modifier</td>
      <td>-b1</td>
    </tr>
    <tr>
      <td>BUILD_NAME</td>  
      <td>LMS_NAME</td>
      <td>The name of the project</td>
      <td>ldc-core</td>
    </tr>
    <tr>
      <td>BUILD_REGISTRY</td>  
      <td>LMS_REGISTRY</td>
      <td>Registry name</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>BUILD_REPO</td>  
      <td>LMS_REPO</td>
      <td>Docker repository name</td>
      <td>ewsdocker</td>
    </tr>
    <tr>
      <td>BUILD_TEMPLATE</td>  
      <td>LMS_TEMPLATE</td>
      <td>Template type: run (console), gui (desktop), daemon (service)</td>
      <td>run</td>
    </tr>
    <tr>
      <td>BUILD_VERS_EXT</td>  
      <td>LMS_VERS_X</td>
      <td>LDC Project version (no modifier)</td>
      <td>-0.1.0</td>
    </tr>
    <tr>
      <td>BUILD_VERSION</td>  
      <td>LMS_VERSION</td>
      <td>Dockerfile version name.</td>
      <td>dbase</td>
    </tr>
    <tr>
      <td>FROM_EXT</td>
      <td>&nbsp;</td>  
      <td>Release Tag (w/o Release Modifier)</td>
      <td>-0.1.0</td>
    </tr>
    <tr>
      <td>FROM_EXT_MOD</td>
      <td>&nbsp;</td>  
      <td>Release Modifier</td>
      <td>-b1</td>
    </tr>
    <tr>
      <td>FROM_PARENT</td>
      <td>&nbsp;</td>  
      <td>LDC Block name</td>
      <td>ldc-core</td>
    </tr>
    <tr>
      <td>FROM_REPO</td>
      <td>&nbsp;</td>  
      <td>LDC Project Name</td>
      <td>ewsdocker</td>
    </tr>
    <tr>
      <td>FROM_VERS</td>
      <td>&nbsp;</td>  
      <td>Dockerfile name</td>
      <td>dcore</td>
    </tr>
    <tr>
      <td>LIB_HOST</td>
      <td>LMSLIB_HOST</td>  
      <td>URL to <i>LDC Library</i> package host.</td>
      <td>bash</td>
    </tr>
    <tr>
      <td>LIB_INSTALL</td>
      <td>LMSLIB_INST</td>  
      <td><i>LDC Library</i> install: 1 = install during build</td>
      <td>0</td>
    </tr>
    <tr>
      <td>LIB_NAME</td>
      <td>LMSLIB_NAME</td>  
      <td>Internal <i>LDC Library</i> name.</td>
      <td>ldc-library</td>
    </tr>
    <tr>
      <td>LIB_VERSION</td>
      <td>LMSLIB_VERSION</td>  
      <td><i>LDC Library</i> Release Tag w/o Release Modifier.</td>
      <td>-0.1.6</td>
    </tr>
    <tr>
      <td>LIB_VERS_MOD</td>
      <td>LMSLIB_VERS_MOD</td>  
      <td><i>LDC Library</i> Release Tag Release Modifier.</td>
      <td>-b1</td>
    </tr>
    <tr>
      <td>OPT_DEBUG</td>
      <td>LMSOPT_DEBUG</td>  
      <td>0 = no debugging, 1 = debug ok</td>
      <td>0</td>
    </tr>
    <tr>
      <td>OPT_TIMEOUT</td>  
      <td>LMSOPT_TIMEOUT</td>
      <td>Debug timeout</td>
      <td>30</td>
    </tr>
    <tr>
      <td>OPT_QUIET</td>
      <td>LMSOPT_QUIET</td>  
      <td>0 = console output from libraries, 1 to block</td>
      <td>0</td>
    </tr>
    <tr>
      <td>RUN_APP</td>
      <td>LRUN_APP</td>  
      <td>Path to the start-up application.</td>
      <td>bash</td>
    </tr>
  </tbody>
</table>  
  
</ul>  
<hr>  
<a name="runvars"></a><b><i>Run-time</i> variables</b>  

  These environment values are created during the <i>docker build</i>.  They can be modified in the <i>docker run</i> and <i>docker create</i> (container build) command script.  

<ul>  
<table border=0>
  <thead>
    <tr>
      <th>&nbsp;Environment&nbsp;<br>&nbsp;Variable&nbsp;</th>
      <th>&nbsp;Usage&nbsp;</th>
      <th>&nbsp;Default&nbsp;<br>&nbsp;Value&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>LMS_BASE</td>
      <td>Path to the directory structure base</td>
      <td>/usr/local</td>
    </tr>
    <tr>
      <td>LMS_CONF</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>LMS_DAEMON</td>
      <td>0=application, 1=daemon (service)</td>
      <td>0</td>
    </tr>
    <tr>
      <td>LMS_DOCKER</td>
      <td>Docker repository name.</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_DOCKER_NAME</td>
      <td>Docker build name.</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_FROM</td>
      <td>Docker name of the parent LDC Block</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_HOME</td>
      <td>User's home directory on the Docker host.</td>
      <td>${HOME}</td>
    </tr>
    <tr>
      <td>LMS_NAME</td>
      <td>The name of the project</td>
      <td>ldc-core</td>
    </tr>
    <tr>
      <td>LMS_PACKAGE</td>
      <td>Version string to display.</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_PARENT</td>
      <td>Docker name of the parent LDC Block</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_REGISTRY</td>
      <td>Registry name</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>LMS_REPO</td>
      <td>Docker repository name</td>
      <td>ewsdocker</td>
    </tr>
    <tr>
      <td>LMS_RUN_NAME</td>
      <td>Docker run name.</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_TEMPLATE</td>
      <td>Template type: run (console), gui (desktop), daemon (service)</td>
      <td>run</td>
    </tr>
    <tr>
      <td>LMS_VERS_EXT</td>
      <td>RELEASE MODIFIER.</td>
      <td>(Computed)</td>
    </tr>
    <tr>
      <td>LMS_VERS_MOD</td>
      <td>Release Modifier</td>
      <td>-b1</td>
    </tr>
    <tr>
      <td>LMS_VERS_X</td>
      <td>LDC Project version (no modifier)</td>
      <td>-0.1.0</td>
    </tr>
    <tr>
      <td>LMS_VERSION</td>
      <td>Dockerfile version name.</td>
      <td>dbase</td>
    </tr>
    <tr>
      <td>LMSLIB_HOST</td>  
      <td>URL to <i>LDC Library</i> package host.</td>
      <td>bash</td>
    </tr>
    <tr>
      <td>LMSLIB_INST</td>  
      <td><i>LDC Library</i> install: 1 = install during build</td>
      <td>0</td>
    </tr>
    <tr>
      <td>LMSLIB_NAME</td>  
      <td>Internal <i>LDC Library</i> name.</td>
      <td>ldc-library</td>
    </tr>
    <tr>
      <td>LMSLIB_VERSION</td>  
      <td><i>LDC Library</i> Release Tag w/o Release Modifier.</td>
      <td>-0.1.6</td>
    </tr>
    <tr>
      <td>LMSLIB_VERS_MOD</td>  
      <td><i>LDC Library</i> Release Tag Release Modifier.</td>
      <td>-b1</td>
    </tr>
    <tr>
      <td>LMSOPT_DEBUG</td>  
      <td>0 = no debugging, 1 = debug ok</td>
      <td>0</td>
    </tr>
    <tr>
      <td>LMSOPT_TIMEOUT</td>
      <td>Debug timeout</td>
      <td>30</td>
    </tr>
    <tr>
      <td>LMSOPT_QUIET</td>  
      <td>0 = console output from libraries, 1 to block</td>
      <td>0</td>
    </tr>
    <tr>
      <td>LRUN_APP</td>  
      <td>Path to the start-up application.</td>
      <td>bash</td>
    </tr>
  </tbody>
</table>  
</ul>  

____  
__Sample Build Argument Declarations__  

<ul>  

    ARG FROM_PARENT
    ARG FROM_REPO
    ARG FROM_VERS
    ARG FROM_EXT
    ARG FROM_EXT_MOD
     
    ARG LIB_INSTALL
    ARG LIB_HOST
    ARG LIB_NAME
    ARG LIB_VERSION
    ARG LIB_VERS_MOD
     
    ARG BUILD_REGISTRY
    ARG BUILD_REPO
     
    ARG BUILD_NAME 
    ARG BUILD_VERSION
    ARG BUILD_VERS_EXT
    ARG BUILD_EXT_MOD
     
    ARG BUILD_TEMPLATE
    ARG BUILD_DAEMON
    ARG BUILD_BASE
     
    ARG BUILD_CATEGORIES
    ARG BUILD_DESKTOP
    ARG BUILD_ICON
     
    ARG OPT_TIMEOUT
    ARG OPT_QUIET
     
    ARG RUN_APP
</ul>  

____  
__Sample Environment Declarations__  

<ul>  

    ENV \
        LMS_BASE=${BUILD_BASE:-"/usr/local"} \
        LMS_DAEMON=${BUILD_DAEMON:-"0"} \
        \
        LMS_TEMPLATE=${BUILD_TEMPLATE:-"run"} \
        LMS_CATEGORIES=${BUILD_CATEGORIES:-"Development"} \
        LMS_DESKTOP=${BUILD_DESKTOP:-"ldc-library-framework"} \
        LMS_ICON=${BUILD_ICON:-"default.png"} \
        \
        LMS_REGISTRY=${BUILD_REGISTRY:-""} \
        LMS_REPO=${BUILD_REPO:-"ewsdocker"} \
        \
        LMS_FROM="${FROM_REPO}/${FROM_PARENT}:${FROM_VERS}${FROM_EXT}${FROM_EXT_MOD}" \
        LMS_PARENT="${FROM_PARENT}:${FROM_VERS}${FROM_EXT}${FROM_EXT_MOD}" \
        LMS_PACKAGE="${LMS_PARENT}" \
        \
        LMS_NAME=${BUILD_NAME:-"ldc-library"} \
        LMS_VERSION=${BUILD_VERSION:-"framework"} \
        LMS_VERS_X=${BUILD_VERS_EXT:-"-0.1.0"} \
        LMS_VERS_MOD=${BUILD_EXT_MOD:-""} 
     
    ENV LMS_VERS_EXT="${LMS_VERS_X}${LMS_VERS_MOD}"
     
    ENV LMS_RUN_NAME="${LMS_NAME}-${LMS_VERSION}${LMS_VERS_EXT}" \
        LMS_DOCKER_NAME="${LMS_NAME}:${LMS_VERSION}${LMS_VERS_EXT}"
     
    ENV LMS_DOCKER="${LMS_REPO}/${LMS_DOCKER_NAME}"
     
    ENV LRUN_APP=${RUN_APP:-"bash"} \
        LMS_HOME= \
        LMS_CONF= \
        \
        LMSOPT_TIMEOUT=${OPT_TIMEOUT:-"30"} \
        LMSOPT_QUIET=${OPT_QUIET:-"0"} \
        LMSOPT_DEBUG=${OPT_DEBUG:-"0"} 
     
    ENV LMSLIB_INST=${LIB_INSTALL:-"0"} \
        LMSLIB_NAME=${LIB_NAME:-"ldc-library"} \
        LMSLIB_VERS=${LIB_VERSION:-"0.1.6"} \
        LMSLIB_VERS_MOD=${LIB_VERS_MOD:-""}
     
    ENV LMSLIB_HOST=${LIB_HOST:-"https://github.com/ewsdocker/ldc-library/releases/download/ldc-library-${LMSLIB_VERS}"}
     
    ENV LMSLIB_VERSION="${LMSLIB_VERS}${LMSLIB_VERS_MOD}"
    ENV LMSLIB_FULLNAME="${LMSLIB_NAME}-${LMSLIB_VERSION}"
     
    ENV LMSLIB_PKG=${LMSLIB_FULLNAME}.tar.gz 
     
    ENV LMSLIB_URL=${LMSLIB_HOST}/${LMSLIB_PKG}
</ul>  

____  
