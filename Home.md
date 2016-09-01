Welcome to the kitten wiki!

## List of changes made by cmacdonald in commit 863878ba0110e577fc12578642d5b9d6c20598cf


Add support for varying the application type:
java/client/src/main/java/com/cloudera/kitten/client/YarnClientParameters.java java/client/src/main/java/com/cloudera/kitten/client/params/lua/LuaYarnClientParameters.java
java/common/src/main/java/com/cloudera/kitten/lua/LuaFields.java*
java/client/src/main/java/com/cloudera/kitten/client/service/YarnClientServiceImpl.java*


credential fixes 
java/client/src/main/java/com/cloudera/kitten/client/service/YarnClientServiceImpl.java*
java/master/src/main/java/com/cloudera/kitten/appmaster/service/ApplicationMasterServiceImpl.java*

node label expressions
java/common/src/main/java/com/cloudera/kitten/ContainerLaunchContextFactory.java
java/common/src/main/java/com/cloudera/kitten/ContainerLaunchParameters.java
java/common/src/main/java/com/cloudera/kitten/lua/LuaContainerLaunchParameters.java*
java/common/src/main/java/com/cloudera/kitten/lua/LuaFields.java*
ava/master/src/main/java/com/cloudera/kitten/appmaster/service/ApplicationMasterServiceImpl.java*
pom.xml

fix for resources
java/common/src/main/java/com/cloudera/kitten/lua/LuaContainerLaunchParameters.java*


support for a named node
java/common/src/main/java/com/cloudera/kitten/lua/LuaContainerLaunchParameters.java*
java/common/src/main/java/com/cloudera/kitten/lua/LuaFields.java*
ava/master/src/main/java/com/cloudera/kitten/appmaster/service/ApplicationMasterServiceImpl.java*

fixes for the way that allocation is made
java/master/src/main/java/com/cloudera/kitten/appmaster/service/ApplicationMasterServiceImpl.java*
java/master/src/main/java/com/cloudera/kitten/appmaster/ApplicationMasterService.java

