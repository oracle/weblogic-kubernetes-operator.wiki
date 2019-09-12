# Welcome to the WebLogic Kubernetes Operator!

## What is it?

The WebLogic Server Kubernetes Operator supports running any of your WebLogic Server and Fusion Middleware Infrastructure domains on Kubernetes. This enables you to encapsulate your entire WebLogic installation and layered applications into a portable set of cloud neutral images and simple resource description files. You can run them on any on-premises or public cloud that supports Kubernetes where you've deployed the Operator.  

Furthermore, the Operator is well suited to CI/CD processes as you can easily inject changes when moving between environments such as from test to production. For example, you can externally inject database URLs and credentials during deployment, or you can inject arbitrary changes to most WebLogic configuration.

The operator uses a common set of Kubernetes APIs to provide support for operations such as: provisioning, life cycle management, application versioning, product patching, scaling, and security. The operator also enables the use of tooling that is native to this infrastructure for monitoring, logging, tracing, security, and CI/CD. 

## Getting Started

The fastest way to experience the operator is to follow the [Quick Start guide](https://oracle.github.io/weblogic-kubernetes-operator/quickstart/), or you can peruse our [documentation](https://oracle.github.io/weblogic-kubernetes-operator), read our [blogs](https://blogs.oracle.com/weblogicserver/weblogic-operator-22-support-for-adf-applications), or try out the [samples](https://oracle.github.io/weblogic-kubernetes-operator/samples/).

## References
 
The operator source code and samples can be found in this [GitHub project repository](https://github.com/oracle/weblogic-kubernetes-operator) and the operator documentation can be found here:

* [Latest Documentation](https://oracle.github.io/weblogic-kubernetes-operator/)
* [2.2 Documentation](https://oracle.github.io/weblogic-kubernetes-operator/2.2.0/)
* [2.1 and Older Documentation](https://github.com/oracle/weblogic-kubernetes-operator/blob/master/site/README.md)
* [Blogs](https://blogs.oracle.com/weblogicserver/how-to-weblogic-server-on-kubernetes)

You can find a pre-built Docker image for the WebLogic Kubernetes Operator image in [Docker Hub](https://hub.docker.com/r/oracle/weblogic-kubernetes-operator).

## Related Projects

* [WebLogic Monitoring Exporter GitHub Project](https://github.com/oracle/weblogic-monitoring-exporter)

* [WebLogic Logging Exporter GitHub Project](https://github.com/oracle/weblogic-logging-exporter)

* [WebLogic Deploy Tooling GitHub Project](https://github.com/oracle/weblogic-deploy-tooling)

* [WebLogic Image Tool GitHub Project](https://github.com/oracle/weblogic-image-tool)
