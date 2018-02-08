# Add build in OpenShift:
`oc new-build https://github.com/cvarjao/s2i-ansible-container.git --strategy=docker -l name=s2i-ansible-container`