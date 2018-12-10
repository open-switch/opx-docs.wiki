XML configuration files are used for setting configuration defaults. Modify these files according to your network needs.

> **CAUTION: Modifying configuration files may negatively affect the default system behavior**.

* `base_qos_init.xml` — default QoS entries applied to the NPU during system bootup as part of the systemd service (file is stored in `/etc/opx/base_qos_init.xml`)

* `base_port_physical_mapping_table.xml` — mapping between physical ports and Linux interfaces, and all interfaces created during system boot up (file is stored in `/etc/opx/base_port_physical_mapping_table.xml`)

* `config.xml` — configuration parameters for the PAS (file is stored in `/etc/opx/pas/config.xml`)

* `device.xml` — platform hardware description (file is stored in `/etc/opx/sdi/device.xml`)

* `dn_nas_default_init_config.xml` — default configuration of objects, such as mirroring, sFlow, and VLANs created during system boot up as part of the systemd service (file is stored in `/etc/opx/dn_nas_default_init_config.xml`)

* `dn_nas_fanout_init_config.xml` — interfaces fanned out during system boot up (file is stored in `/etc/opx/dn_nas_fanout_init_config.xml`)

* `entity.xml` — platform hardware entity resource association (file is stored in `/etc/opx/sdi/entity.xml`)

* `env_tmpctl_config.xml` — environmental parameters, such as sensor names and the algorithm for the temperature control module (file is stored in `/etc/opx/env-tmpctl/config.json`)

* `init.xml` — NPU-related settings during system boot up, such as physical port settings and hashing algorithms (file is stored in `/etc/opx/sai/init.xml`)

* `mac_address_alloc.xml` — MAC allocation for interfaces (file is stored in `/etc/opx/mac_address_alloc.xml`)

* `nas_master_list.xml` — all ACL entries installed during boot up (file is stored in `/etc/opx/acl/nas_master_list.xml`)

* `nas_detail_list.xml` — all fields for ACL entries in the `nas_master_list.xml` file (file is stored in `/etc/opx/acl/nas_detail_list.xml`)

* `phy_media_default_npu_setting.xml` — transceiver information, such as transceiver type and speed (file is stored in `/etc/opx/phy_media_default_npu_setting.xml`)