
kops create cluster --name kloudjunction.xyz --state=s3://kloudjunction.xyz --zones=us-east-1a --node-count=0 --node-size=t2.micro --node-volume-size 0 --master-size=t2.medium  --master-volume-size 10 --dns-zone=kloudjunction.xyz


 * list clusters with: kops get cluster 
 * edit this cluster with: kops edit cluster kloudjunction.xyz
 * edit your node instance group: kops edit ig --name=kloudjunction.xyz nodes-us-east-1a
 * edit your master instance group: kops edit ig --name=kloudjunction.xyz master-us-east-1a
After editing run 

kops update cluster --name=kloudjunction.xyz --state=s3://kloudjunction.xyz --yes

 kops update cluster $NAME => to preview changes
 kops update cluster $NAME --yes => to apply changes
 kops rolling-update cluster $NAME => to preview changes
 kops rolling-update cluster $NAME --yes => to apply changes

Rolling update in kops is used when the reboot is happening at instance level

https://kops.sigs.k8s.io/operations/rolling-update/

export KOPS_STATE_STORE=s3://kloudjunction.xyz

export NAME=kloudjunction.xyz

printenv => to print the environment variables or we can add environmental variables in .bashrc



vi .bashrc 
   export KOPS_STATE_STORE=s3://kloudjunction.xyz
   export NAME=kloudjunction.xyz
   alias ku='kubectl'
source .bashrc

kops get cluster -o yaml => will give info of the cluster, here name is taken from env

kops edit ig nodes

To keep the subnets and topology to private we need to use 3rd party networks not kubenet which is default one.

*tmux usage
*watch -n1 kubectl get nodes


To connect to the management server from mgmt server
ssh -i .ssh/id_rsa admin@ip-of-master


etcdClusters:
- etcdMembers:
  - instanceGroup: master-us-east-1a
    name: a-1
    volumesize: 5
  name: main
- etcdMembers:
  - instanceGroup: master-us-east-1a
    name: a-1
    volumesize: 5
  name: events

above changed the etcd volumes to 5 from 20


