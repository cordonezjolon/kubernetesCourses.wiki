# List of commands to use Kubernetes
## Get objects
* `kubectl get <TypeObject> <NameObject>`

## Create or update objects
* `kubectl <create or apply> -f fileName.yaml`

## Delete objects
* `kubectl delete <TypeObject> <NameObject>`

## Describe objects
* `kubectl describe <TypeObject> <NameObject>`

## Edit objects definition
* `kubectl edit <TypeObject> <NameObject>`

## Scale command to change number of replicas
* `kubectl scale <TypeObject> <NameObject> --replicas=<NumberOfReplicas>`

## Apply changes from file create/ update
* `kubectl apply -f <FileName>`

## Deployment commands
* Apply version changes to deployment `kubectl rollout deployment/<DeploymentName>`
* View deployment history `kubectl rollout history deployment/<DeploymentName>`
* Rollback deployment  `kubectl rollout undo deployment/<DeploymentName>`
* Status deployment current status/ status logs `kubectl rollout status deployment/<DeploymentName>`