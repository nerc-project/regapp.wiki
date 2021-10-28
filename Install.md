   # Registration Application Installation

   The following describes development and producton installations.

   ## Development

  The following details installation of regapp in a development environment using minikube running on kvm2.

   The general steps are

   * Create a clean minikube environment
   * Install keycloak and kubeseal operators using kubectl
   * Install keycloak and kubeseal instances using kubectl
   * Apply manual config to keycloak
   * Install regapp using skaffold
   * Apply manual config to regapp

---

### Minikube Clean Install

* Stop and delete minikube
  * minikube stop
  * minikube delete
* Restart minikube with olm, ingress and dashboard addons
  * minikube start --addons olm --addons dashboard --addons ingress --driver=kvm2
* Configure devemopment machine hostname resolution
  * Your local host and your minikube cluster VM need to be able to resolve keycloak.mss.mghpcc.org and regapp.mss.mghcc.org.
  * Get your cluster IP - minikube ip
  * Edit your /etc/hosts file and add entries for keycloak and regapp pointing to the cluster IP
  * HUP the dnsmasq instance for the default kvm network so that it will pick up the /etc/hosts changes.
    * ps aux | grep dnsmasq | grep default
    * sudo kill -HUP <pid> <pid>
* Validate that the minkube VM resolves the addresses correctly
    * minikube ssh
    * ping regapp.mss.mghpcc.org
    * ping keycloak.mss.mghpcc.org
* Spin the dashboard back up
  * minikube dashboard
---

### Clone repos ###
* Clone nerc-project/nerc-k8s-operators
* Clone nerc-project/regapp

### Install the External Secrets operator

* kc apply -k nerc-k8s-operators/k8s/overlays/local/external-secrets
* Wait for stabilization

---

### Install the Keycloak Operator

* kc apply -k regapp/kubernetes/operators/overlays/dev
* Wait for operator workloads to stabilize
---

### Install Keycloak
* kc apply -k regapp/kubernetes/keycloak/overlays/dev
* wait for stabilization
  * Checking the keycloak log to make sure that it has finished its initialization is a good thing to do as it can take a few minutes to complete.
  * kc logs -f -n keycloak keycloak-0
---
### Manual Keycloak Config
* Find keycloak login credentials by visiting the dashboard and looking for the credential-mss-keycloak secret in the keycloak namespace
* Visit https://keycloak.mss.mghpcc.org and login using credentials from secret
* Add Cilogon Client Secret
  * Retrieve client secret from  vault (secrets/regapp/oauth2proxy/cilogon/OAUTH2_PROXY_CLIENT_SECRET)
  * In keycloak, select "Identity Providers" from the left-hand navigation menu
  * Click on the "cilogon" provider
  * enter the client secret
* Add service account roles for regapp client
  * Visit the regapp client in the UI
  * Select the "Service Account Roles" tab
  * In the "Client Roles" dropdown pick "realm-management"
  * Select all the roles in the "Available Roles" pane and add them
* Add IdP mapper
  * Select "Identity Providers" from the left-hand navigation menu
  * Click on the "cilogon" provider
  * Click the "mappers" tab
  * Click "Create" add a mapper with the following:
    * Name: cilogon_idp_name
    * Sync Mode Override: import
    * Mapper Type: Attribute Importer
    * Claim: idp_name
    * User Attribute Name: cilogon_idp_name
* Modify logon flow to redirect to cilogon directly
  * Select "Authentication" from the left-hand navigation menu
  * Pick the "Flows" tab (that's the default when you land there...)
  * Select the "Browser" flow from the dropdown
  * Find the row with the Auth Type "Identity Provider Redirector"
    * Click the "actions" link in the last column of that row and select "Config"
    * Add the following configuration
      * Alias: cilogon_auth_config
      * Default Identity Provider: cilogon
---
### Install Regapp

* Install regapp namespace (tldr; kept out of base kustonization because of default delete behavior in skaffold)
    * kc apply -f regapp/kubernetes/regapp/overlays/prod/namespace.yml
* Move to the regapp directory and execute "skaffold dev"
---
### Manual Regapp config

* Apply migrations
    * kc exec -it -n regapp <podname> -- bash
    * python manage.py migrate
* Add correct client key to keycloak
    * Client key cannot be protected in keycloak operator manifest so a dummy is put there
    * Find client key from oauth2-secret-cilogon secret in the regapp namespace using the dashboard
    * Visit https://keycloak.mss.mghpcc.org
    * Select "Identity Providers" in the left-hand navigation panel
    * Click the cilogon provider
    * Enter the client secret found from the dashboard into the "Client Secret" field and save
   
---   
## PRODUCTION
* Added catalog source for regapp -> operatorhub
   