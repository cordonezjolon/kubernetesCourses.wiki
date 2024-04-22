Node Authorizer 
This happend when the kubelet inside the Cluster request information about the cluster. 

![image](https://github.com/cordonezjolon/kubernetesCourses/assets/34918643/92c1c8f4-c89d-4b9b-979e-9bc4895ac788)

ABAC 
You can create a policy file and pass into the API server, but every time you want to grant access, you have to edit and restart the API Server. Is had to manage.

![image](https://github.com/cordonezjolon/kubernetesCourses/assets/34918643/99c5acc9-6ac3-4673-9c26-427d86d8e628)

RBAC 
You can create roles and assing to a user or group of users to access and edit object inside the cluster. 

![image](https://github.com/cordonezjolon/kubernetesCourses/assets/34918643/f6eb33aa-99b2-4220-a022-078e53592f36)

Webhook
You can use an external tool to manage athorization kube API is going to ask to a external tool like Open Policy Agent if the user can execute that action if Open Policy say Yes! then the user is going to get the correct response. 

![image](https://github.com/cordonezjolon/kubernetesCourses/assets/34918643/ef99824d-889b-41e4-88c7-bbb12b689594)
