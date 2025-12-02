//1. Deploy an APIGW name 'Oauth2'
//2. Deploy an APIGW name 'Weather_product'
//3. Deploy an KMS - CMK 
      + Assign Key user to Oauth2_server.lambda       + Assign Key user to Gatekeeper.Lambda //4. Create a DynamoDB.Table. Order to validate Client credential //5. Create a Oauth2_server.lambda. Assign a new policy to exec on DynamoDB | +
//6. Create a Gatekeeper.Lambda. Assign a new policy to exec on KMS.publickey
//7. Create a new EKS cluster 'init_world'
      + attached a recommend role for Cluster       + attached a recommend role for node
      + create private subnet for all func.layer
//8. Deploy service.manifest <<<Build by jenkin CICD>>>
//9. Create a VPClink. exposing App though NLB integrated //10. Create Ingress/ingress controller by AWS LB //11.. config APIGW manual
//12.. Test POSTMAN >>>> export

1. high availability

- multi Azs ( >2) per layer. Layer common service | Layer core service | Layer shared service | NLB
2. Fault tolerant ( AWS service)
3. production ready infrastructure using Kubernetes
- Using EKS fargate high config to balance both Cost/Performance
- Disable Internal DNS. Focre routing to NLB endpoint instead of internal endpoint(namespace.servicename)
- Enable traffic flow in both NLBs. Not single NLB
- Ultilize SG per service to avoid BlackHole/Infinity loop in term of Network >>> drop packet >>> lost transaction
- include F5 Lift/Shift traffic btw DR/DC site at Border level.  + Filter traffic by POP
-  + Advanced WAF engine  + Rich- SIEM Dashboard
- Using AWS LB instead of Nginx Ingress Controller
*** Using karpenter or keda to scale based time-slot
*** Add a keda/karpenter scale by time slot


Here the PDF file show Production Grade at my previous company.