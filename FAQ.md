#FAQ

## [Which servlet containers are compatible with the plugin ?][compatibility]

See this [feature matrix](https://github.com/dlecan/play2-war-plugin/blob/develop/README.md).

## [How to deploy Play 2.0 applications on JBoss 7 @Cloudbees ?][jboss7-deployment-at-cloudbees]

After each deployment of you application, you need to run this :

    bees app:update my-app disableProxyBuffering=true
