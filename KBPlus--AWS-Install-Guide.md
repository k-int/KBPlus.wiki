WORK IN PROGRESS!!!!

Create AWS and RDS instances - Take care to make them in the same security group!

# Base OS Config

    apt-get install apache2 libapache2-mod-shib2 tomcat7-user libshibsp6 libtcnative-1
    sudo add-apt-repository ppa:webupd8team/java 
    sudo apt-get update
    sudo apt-get install oracle-java7-installer
    adduser kbplus

#Tomcat app config

    sudo su - kbplus
    tomcat7-instance-create tomcat
    Edit tomcat/conf/server.xml to uncomment the APR loader (~line 26)
    <!--APR library loader. Documentation at /docs/apr.html -->
    <Listener className="org.apache.catalina.core.AprLifecycleListener" SSLEngine="on" />
    mkdir ~/.grails
    Edit ~/.grails/demo-config.groovy Example file follows


    datasource.url='jdbc:mysql://AWSHOSTNAME.rds.amazonaws.com/kbplus?autoReconnect=true&useUnicode=true&characterEncoding=UTF-8'
    dataSource.username='kbplus'
    dataSource.password='knowplus'
    aggr.es.cluster='elasticsearch'
    publicationService.baseurl='http://knowplus.edina.ac.uk:2012/kbplus/api'
    SystemBaseURL="http://localhost:8080/demo"
    docstore='http://deprecated/deprecated'
    kbplusSystemId='AWSTestIntsance'
    ZenDeskBaseURL='https://projectname.zendesk.com'
    ZenDeskLoginEmail='Zen.Desk@Host.Name'
    ZenDeskLoginPass='Zen.Desk.Password'
    KBPlusMaster=true
    juspThreadPoolSize=10
    sysusers=[
      [ name:'admin', pass:'change_admin_pass', display:'Admin', roles:['ROLE_ADMIN', 'ROLE_USER' ] ]
    ]
    JuspApiUrl='https://www.jusp.mimas.ac.uk/'

# Shib Config

You will need to edit /etc/shibboleth/shibboleth2.xml and set the entityId - For our test case, this is 'https://kbplus.k-int.com/shibboleth', you should use whatver URI you have registered as an SP. You will also need to configure SSO according to local policy and configuration. in UKFAM, we add

    <SSO discoveryProtocol="SAMLDS" discoveryURL="https://wayf.ukfederation.org.uk/DS">
        SAML2 SAML1
    </SSO>
