1. helm chart ingress-per-domain enhancements (2.0)   
   - add support for TLS  
   - add support for host-routing and path-routing  
   - label the ingress yaml with domainUID

1. Update LB READMEs (2.0)  
  To update doc based on [the sample flow](http://aseng-wiki.us.oracle.com/asengwiki/display/ASDevWLS/2.0+Samples+Flow).

1. Investigate: how to enforce https and redirect http to https for LBs (2.0)  
  This is the the best practice.  
  Currently both http and https are enabled by default.  

1. unit testing samples and charts (post2.0?)

1. enhance the TLS-enabled Ingress samples to show SNI scenario (post2.0?)  
   SNI is the conceptual equivalent to HTTP/1.1 name-based virtual hosting, but for HTTPS.  
   More background: https://en.wikipedia.org/wiki/Server_Name_Indication.  
   Two conditions to meet for SNI:
   1. multiple WLS domains share the same entry point
   1. each WLS domain has its own certificate  

   current status:  
   - Traefik sample meets i but not ii
   - Voyager meets ii but not i

1. use ConfigMap for apache configuration (post2.0?)