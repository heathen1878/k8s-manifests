# Kubectl command reference

[Home](README.md)

## General

`kubectl explain noun`

e.g. 

`kubectl explain pod`
`kubectl explan pod.spec`

kubectl verb noun -n namespace -o format

e.g. 

kubectl get pods -n namespace-name -o wide

`kubens` can be used to switch or display namespaces 

## Pods

`-A` gets resources in all namespaces

`-l key=value` get resources with that specific label - e.g. `kubectl get pods -l type=frontend -n pods`

`kubectl describe pod pod-name` can display the labels...or your manifest would too





