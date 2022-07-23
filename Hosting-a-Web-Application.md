In order to host a web application, a couple of components are needed:
* [Cloud Storage](https://console.cloud.google.com/storage/browser) -- this is where the static files are hosted
* [A Load Balancer](https://console.cloud.google.com/net-services/loadbalancing/) -- the load balancer routes traffic to your bucket
* [Workload Identity Federation](https://console.cloud.google.com/iam-admin/workload-identity-pools) -- if you want to automatically deploy from a pipeline

# Cloud Storage

Simply create a new bucket where your static files will be uploaded.
Assuming this is a website that should be publicly accessible from the internet, make sure you make the bucket accessible as well (by granting `Storage Object Viewer` to `allUsers`).

# Load Balancing

A HTTP/HTTPS load balancer needs to be set up, such that incoming traffic is routed to the correct place.

# Workload Identity Federation

To authenticate from a pipeline, Workload Identity Federation is recommended.
To do so, follow these instructions: [Setting up Workload Identity Federation](https://github.com/google-github-actions/auth#setting-up-workload-identity-federation)

# Useful guides

* [Host a static website | Cloud Storage | Google Cloud](https://cloud.google.com/storage/docs/hosting-static-website)