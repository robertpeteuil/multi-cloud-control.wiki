# Tips for adding AliCloud Support to Multi-Cloud-Control

This wiki page will describe the changes necessary to add AliBaba Cloud to MCC.  When I developed MCC, I did not anticipate adding additional providers.  Therefore the provider names are hardcoded into several functions.

To add the new functions to authenticate and communicate with AliCloud, you will need to refer to the [Apache LibCloud docs](https://libcloud.readthedocs.io/en/latest/compute/drivers/aliyun_ecs.html)

This is not necessarily a complete list of all changes, but should be enough to get started.

## Use `alicloud` to reference AliCloud provider in code

- The modules & functions use specific provider names as dictionary keys through the code
- In order to be consistent with the current providers, the AliCloud provider name must be short and lower-case
  - current provider names `aws`, `azure`, and `gcp`
  - I suggest `alicloud` (this is used in the examples below)

## The new provider name needs to be added in these locations:

- **module `core.py`** – reads the configuration file and provider credentials
  - function `config_cred` reads the config file, but only sections with names in the var `expected`
  - The new provider name must be added to the list in line 117 
    - `expected = ['aws', 'azure', 'gcp', 'alicloud']`
- **sample configuration file `config.ini`**
  - in the `[info]` section - the new provider name must be added to the string on on line 20
    - `providers = aws,azure,gcp,alicloud`
  - an example section for alicloud must be added called `[alicloud]`
    - under the new `[alicloud]` section the new alicloud authentication variables are defined
    - the new variable names must be unique as they are used as dict keys with the `cred` dictionary
      - good variable name: `ali_region`, `ali_access_key_id` and `ali_ access_key_secret`
- **module `cldcnct.py`** - authenticates with each provider & retrieves an object for each instance
  - This module is multi-threaded, and functions `get_conns` and `get_data` use complicated constructs
  - First create three new functions
    - `conn_ali(cred, crid)` - duplicate  the `conn_aws` function & adjust for alicloud
      - defining the driver with the Apache Libcloud AliCloud Provider  
        - likely `driver = get_driver(Provider.ALIYUN_ECS)`
      - create a connection object `ali_obj` by using the `driver()` object that specifies
        - credentials necessary to authenticate with AliCloud based on Apache Libcloud docs
        - use the variable-names defined in config.ini & read them from the `cred` dict
          - in the format `cred['ali_region']` and likewise for `ali_access_key_id` and `access_key_secret`
      - change error messages to specify AliCloud
    - `nodes_ali(c_obj)` -  duplicate  the `nodes_aws` functions & adjust for alicloud
      - create a nodes object called `ali_nodes`
    - `adj_nodes_ali(ali_nodes)` - duplicate  the `adj_nodes_aws` function & adjust for alicloud
      - this function normalizes the data, as all providers return node-data in slightly different json formats
      - these settings must be set - `.cloud`, `.cloud_display`, `private_ip`, `public_ip`
      - other settings like `.zone`, `.size`, and `.type` are set based on the results returned by `alicloud`
  - After the function have been created - reference them in the get-connection & get-data functions
    - Adjust function `get_conns`
      - Add key,value pair `"alicloud": conn_ali` to the dictionary `cld_svc_map` at the top of the function
    - Adjust function `get_data`
      - Add key,value pair `"alicloud": nodes_ali` to the dictionary `cld_svc_map` at the top of the function
- **module `uimode.py`** - controls the persistent UI mode
  - function `cmd_startstop` includes a dictionary names `cld_lu`
    - For the stated providers, it defines the number of seconds to wait when stopping an instance
    - This is necessary because azure & aws respond to stop commands before the metadata has changed
      - This can cause the refreshed instance data to incorrectly display `running` after a stop command
      - Therefore, the `cld_lu` dict tell the function
        - the providers to add a delay after stopping, how many seconds, and what message to display





