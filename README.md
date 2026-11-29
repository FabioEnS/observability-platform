# Observability Platform

Project three of my cloud/DevOps portfolio. I monitor the hello-web app running on my EKS cluster using Prometheus and Grafana, installed with Helm.

## Goal

Build dashboards and alerts for hello-web, then break things on purpose and watch how the monitoring reacts, like a small version of real SRE work.

Observability Platform
Project three of my cloud/DevOps portfolio. I monitor a small app running on an Amazon EKS cluster using Prometheus and Grafana, installed with Helm. Then I break things on purpose and watch how the monitoring reacts, like a small version of real SRE work.
What I Built
• An EKS cluster rebuilt from the Terraform code in my eks-platform project, with two t3.medium nodes (upgraded from t3.small so the monitoring tools have enough memory).
• Prometheus and Grafana installed as one bundle with Helm, using the kube-prometheus-stack chart, in their own monitoring namespace.
• The hello-web app (nginx, 3 replicas) deployed from the manifests in my eks-platform repo, so there was something real to watch.
How It Works
• Prometheus collects numbers from the cluster, like CPU and memory for every pod, roughly every 30 seconds.
• Grafana turns those numbers into dashboards. I used the ready-made dashboard Kubernetes / Compute Resources / Namespace (Pods) with the namespace set to default.
• I reached both tools with kubectl port-forward tunnels (Grafana on port 3000, Prometheus on port 9090), so nothing was exposed to the internet.
Failure Test: Delete a Pod on Purpose
I deleted one of the three hello-web pods and watched what happened.
• Kubernetes started a replacement within about 10 seconds, because the deployment says three copies is the rule (self-healing).
• On the Grafana CPU graph, the deleted pod's line ended and a new line started when the replacement began. The graph showed four pod names, but only three were running, because it keeps the history of the pod that died.
[SCREENSHOT: Grafana graph showing the pod replacement]
Alerts
The Prometheus Alerts page comes with many built-in rules, such as KubePodCrashLooping, which fires when a pod keeps crashing. With the cluster healthy, all of them showed as inactive. I did not trigger a crash-loop alert in this session to keep cluster time (and cost) down. That is a good next step.
[SCREENSHOT: Prometheus alerts page with rules inactive]
[SCREENSHOT: Terminal showing nodes Ready and pods running]
Issues Hit and How I Fixed Them
1. Empty panels on the Grafana dashboard
Symptom: The CPU and memory utilization panels at the top said "No data".
Cause: Those panels compare usage to the requests and limits set on each pod, and my hello-web manifest does not set any. The new pods were also only a few minutes old.
Fix: Looked at the CPU Usage and Memory Usage graphs further down the same dashboard, which do not depend on limits, and set the time range to the last 15 minutes. The lines for all three pods showed up.
2. Finding the Grafana password
Symptom: I was not sure the default login would work.
Fix: Read the real admin password from the Kubernetes secret monitoring-grafana in the monitoring namespace, decoded it from base64, and logged in as admin.
Lesson: Passwords in Kubernetes secrets are stored encoded, not hidden. Anyone with access to the secret can decode it, so access to secrets needs to be tightly controlled.
3. Case-sensitive file name in Git
Symptom: git add did nothing for my starter README.
Cause: Windows ignores uppercase and lowercase in file names, but Git does not. The file was saved as readme.md while I typed README.md.
Fix: Renamed the file to the standard README.md, then added and committed it.
Cost and Teardown
Item
Approximate cost
EKS cluster
$0.10 per hour
Two t3.medium nodes
about $0.08 per hour
NAT gateway and Elastic IP
about $1 per day
The whole stack runs at about 22 cents an hour, so a three-hour session costs well under a dollar. I followed the same pattern as my other projects: build, test, destroy. At the end I removed the monitoring release and the app, ran terraform destroy (24 resources destroyed), then ran a stray-resource check for NAT gateways, Elastic IPs, and EKS clusters in us-east-1. All came back clean, so nothing is left running.
What I Would Add Next
• Trigger a real alert, such as a crash-looping pod, and watch it go from pending to firing.
• Set CPU and memory requests and limits on hello-web so the utilization panels fill in.
• Send alerts to an email or chat channel with Alertmanager.
• Write a custom dashboard for the app instead of using only the ready-made ones.
Status
Built, tested, and torn down. No cloud resources are running.