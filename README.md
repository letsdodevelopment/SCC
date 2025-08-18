# Security Context Constraints (SCCs)

Restricts privilege
    - users
    - ports (80,443 or anything below 1024)

To get the available SCC, try the following command

```shell

oc get scc -o name

securitycontextconstraints.security.openshift.io/anyuid
securitycontextconstraints.security.openshift.io/hostaccess
securitycontextconstraints.security.openshift.io/hostmount-anyuid
securitycontextconstraints.security.openshift.io/hostmount-anyuid-v2
securitycontextconstraints.security.openshift.io/hostnetwork
securitycontextconstraints.security.openshift.io/hostnetwork-v2
securitycontextconstraints.security.openshift.io/hostpath-provisioner
securitycontextconstraints.security.openshift.io/machine-api-termination-handler
securitycontextconstraints.security.openshift.io/node-exporter
securitycontextconstraints.security.openshift.io/nonroot
securitycontextconstraints.security.openshift.io/nonroot-v2
securitycontextconstraints.security.openshift.io/privileged
securitycontextconstraints.security.openshift.io/restricted
securitycontextconstraints.security.openshift.io/restricted-v2

```

## Getting more details of specific SCC

simply type `oc describe scc anyuid` here you get the information
about the group which are allowed to run any uid.

### Why containers might fail?

Esp the containers downloaded from the Docker/another registry have
userid mentioned in the containerfile, and port e.g. below 1024
This won't work. Because with OpenShift is using restricted-v2 as SCC
and it always uses random uid and it cannot start service which listens
on privilege port (<1024)

In case you wish the container using different SCC, then you must
create service account (sa) and bound it to the deployment. Here are the steps

```shell
# step:01 create sa using admin role
oc create serviceaccount <ServiceAccountName> -n <NameSpace_Name>

# step:02 assign sa right privilege
oc adm policy add-scc-to-user <SCCName> -z <ServiceAccountName>

# step:03 assign sa to the deployment using non-admin role
oc set serviceaccount deployment <DeploymentName> <ServiceAccountName>

```

## Guide to use SCC

Take image e.g. gitlab community edition

- step:01 login using non-admin account 
e.g. developer user in CRC and create project of your choice
 `oc new-project myscc`

- step:02 run `podman search github` and select gitlab-ce as shown below

```shell
NAME                                               DESCRIPTION
docker.io/gitlab/gitlab-ce                         GitLab Community Edition docker image based...
```

- step:02 deploy using new-app command

```shell
 oc new-app --name mygitlab --image docker.io/gitlab/gitlab-ce

##############################################################################################
--> Found container image 8aad4c8 (2 days old) from docker.io for "docker.io/gitlab/gitlab-ce"

    * An image stream tag will be created as "mygitlab:latest" that will track this image

--> Creating resources ...
    imagestream.image.openshift.io "mygitlab" created
    deployment.apps "mygitlab" created
    service "mygitlab" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose service/mygitlab'
    Run 'oc status' to view your app.
##############################################################################################
```

- step:03 check the logs from the pod. It might not be clear why
    it is failing, but look for permission denied

```shell
oc logs pod/mygitlab-77d6f8cc6c-zbc7r | grep denied
##############################################################################################
ln: failed to create symbolic link '/etc/ssh/ssh_host_rsa_key': Permission denied
```

- step:04 login with admin privileges check which SCC is suitable for this

```shell
oc get deployment mygitlab -o yaml | oc adm policy scc-subject-review -f -

RESOURCE              ALLOWED BY
Deployment/mygitlab   anyuid

# Above output confirms we can use anyuid scc
```

- step:05 Create a service account with name gitlab-sa

```shell
oc create serviceaccount gitlab-sa

# assuming you need service account in same namespace,
# otherwise please mention --namespace=<nameOfTheNamespace>
```

- step:06 now associated service account with scc

```shell
oc adm policy add-scc-to-user anyuid -z gitlab-sa
clusterrole.rbac.authorization.k8s.io/system:openshift:scc:anyuid added: "gitlab-sa"

# do not forget -z option

```

- step: 07 now login with non-admin privileges and set service account to the deployment which is in failed state

```shell
oc set serviceaccount deploy/mygitlab gitlab-sa
# deployment.apps/mygitlab serviceaccount updated
```

- step: 08 check the pods are up and running. If they do not, then restart the deployment
        using `oc rollout restart deployment mygitlab`

- step: 09 optionally you can expose service. using oc expose service
