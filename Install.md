   # Registration Application Installation

   The following describes development and producton installations.

   ## Development

  The following details installation of regapp in a development environment using minikube running on kvm2.

   The general steps are

   * Create a clean minikube environment
   * Install keycloak and crunchydata operators (kubectl)
   * Install the keycloak instance (kubectl)
   * Apply manual config to keycloak (keycloak admin web ui)
   * Install regapp database cluster(kubectl)
   * Install and run regapp (skaffold)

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
---

### Configure local vault ###
 * Install software
   * Install hashicorp vault via platform package manager
   * Install "safe" program from https://github.com/starkandwayne/safe
     * Note: Single go binary, available in release at github
 * Start vault in dev mode
   * vault server -dev -dev-listen-address=0.0.0.0:8200
 * Load vault data
   * Obtain gpg encrypted "safe export"
   * Load encrypted data
     * Authenticate safe to vault:
       * "safe auth token"
       * copy and paste the root token from startup
     * gpg -d *encrypted_file* | safe import -
---

### Install the External Secrets operator
* Fetch the root token from the local Vault and edit nerc-shift-secrets.yml in the local overlay
  * Option to use remote Vault:
    * Edit kustomization file to use credentials patch instead of the default one in the local overlay
    * Fetch the service account token for external-secrets SA and edit nerc-shift-secrets.yml file in dev overlay
* kc apply -k nerc-k8s-operators/k8s/overlays/local/external-secrets
* Wait for stabilization
---

### Install the crunchy operator
* kc apply -k nerc-k8s-operators/k8s/base/postgres
* wait for stabilization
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
### Install Regapp-db

* Note that DB needs to be stable before starting regapp container. If container runs before database is stable, migration attempt fails and does Bad Things. 
* Install crunchdata postgres cluster
    * kc apply -k regapp/kubernetes/regapp-db/base
    * Wait for stabilization!!
---
### Install Regapp

* Install regapp namespace (tldr; kept out of base kustonization because of default delete behavior in skaffold)
    * kc apply -f regapp/kubernetes/regapp/overlays/prod/namespace.yml
* Set docker redirection for minikube correctly
    * eval $(minikube docker-env)
* Move to the regapp directory and execute "skaffold dev"
   
---   
## PRODUCTION

### Prerequisites
* Keycloak has been installed and the NERC realm has been setup using the NERC keycloak realm custom resource manifest
* Keycloak manual changes have been applied per description above
* External secrets operator installed and working properly with vault
* Crunchydata operator installed
---

### Install Regapp-db

* Install crunchdata postgres cluster
    * oc apply -k regapp/kubernetes/regapp-db/base
    * Wait for stabilization (see note above)!!
---
### Install Regapp

* Install regapp 
    * oc apply -k regapp/kubernetes/regapp/overlays/prod



* Added catalog source for regapp -> operatorhub
   