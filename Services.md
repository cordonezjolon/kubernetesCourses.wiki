## NodePort Service

This kind of service can expose a service outside the node to be accessed by clients.

![image](https://github.com/cordonezjolon/kubernetesCourses/assets/34918643/a0441bb4-8d1f-4bb6-9067-df77c189dbf6)

Code exampole:
```
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008
  selector:
    app: myapp
  
```