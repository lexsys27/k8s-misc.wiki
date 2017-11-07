Kubernetes deployment methods
-----------------------------

Kubeadm - [reference][1] and [quick start guide][2]

- in beta today
- can't build HA clusters
- assumes machines provisioned

[1]: https://kubernetes.io/docs/admin/kubeadm/
[2]: https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/

Different Links
---------------

`cfssl` tool from Cloud Flare helps with generating certificate bundles. The [blog post][3] describes reasoning behing this tool development and code can be found in [projects github][4]

[Minicube][5] - run k8s single-node cluster in the vm on the laptop

[Helm charts][6] - kurated list of applications running on top of k8s

[Children's Illustrated Guide to Kubernetes][7] - how to explain a child what k8s is

[Traefik][8] - reverse proxy for k8s. Why to use it instead of `nginx-ingress`?

[Linkerd][9] - service discovery used by Monzo

Some good advice on [k8s patterns][10]

[Source of reading][11] about kubernetes ecosystem: awesome-kubernetes

[3]: https://blog.cloudflare.com/introducing-cfssl/
[4]: https://github.com/cloudflare/cfssl
[5]: https://github.com/kubernetes/minikube
[6]: https://github.com/kubernetes/charts
[7]: https://deis.com/blog/2016/kubernetes-illustrated-guide/
[8]: https://github.com/containous/traefik
[9]: https://linkerd.io/
[10]: https://github.com/gravitational/workshop/blob/master/k8sprod.md
[11]: https://github.com/ramitsurana/awesome-kubernetes