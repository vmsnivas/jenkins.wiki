# Tomcat installation

* Verify the Java installation
	_# java -version_

* Set the Java home and Path
	_# echo "export JAVA_HOME=/usr/java/jdk1.8.0_91/" >> ~/.bashrc_
	_# echo "export JAVA_HOME=/usr/java/jdk1.8.0_91/" >> /etc/bashrc_
	_# echo "export PATH=$PATH:$JAVA_HOME/bin/" >> /etc/bashrc_
	_# echo "export PATH=$PATH:$JAVA_HOME/bin/" >> ~/.bashrc_

* Download tomcat application from the following site in tar.gz format
	_https://tomcat.apache.org/download-70.cgi_

* Make a custom application directory and untar the tomcat application
	_mkdir /u01_
	_cp -prv ~/Downloads/apache-tomcat-7.0.69.tar.gz /u01/_
	_cd /u01_
	_tar -xzvf apache-tomcat-7.0.69.tar.gz_

* Create a soft link for the unzipped directory as tomcat
	_ln -s apache-tomcat-7.0.69 tomcat_

* Copy the jenkins.war file into webapps directory
	_cp -prv `locate jenkins.war` /u01/tomcat/webapps/_

* Now clone the "Jenkins" repo from Linux-Library git account "vmsnivas"
  and copy the tomcat script from the scripts dir to /sbin
	_mkdir /git_
	_cd /git_
	_git clone https://github.com/vmsnivas/jenkins.git_
	_cp -prv /git/jenkins/scripts/tomcat /sbin/_

* Now start the tomcat application
	tomcat start

NOTE : Here you'll face some problems as the default ports of Jenkins and Tomcat are the same (8080)
	So we'll change the Jenkins port to some other in my case i am using 18080. Also will change
	the hostname, users and roles in tomcat

* To change the default port of Jenkins edit "/etc/sysconfig/jenkins"
	**JENKINS_PORT="18080"**

* Now let us configure the Tomcat
	- Change the hostname from "localhost" to "dev1.linux-library.ll"
		_<Engine name="Catalina" defaultHost="dev1.linux-lirary.ll">_
		_<Host name="dev1.linux-library.ll"  appBase="webapps"_

* Configure a user to manage the UI. Edit "/u01/tomcat/conf/tomcat-users.xml" and add the following 
  above "</tomcat-users>" tag.
	_<role rolename="manager-gui"/>_
	_<role rolename="tomcat"/>_
	_<user username="arjun" password="aDminTom" roles="tomcat,manager-gui"/>_

* Now you can be able to use Jenkins through Tomcat. All you need to do is to load the below url
	_**http://dev1.linux-library.ll:8080/jenkins/**_