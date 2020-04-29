## HDFS encryption

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-hdfs-encryption/content/hdfs_data_at_rest_encryption.html

HDFS encryption is one of the safety features of HDP/Hadoop. "Wire encryption" protects data "in motion", HDFS encryption protects data "at rest". It allows HDP/Hadoop to be deployed in an environment where vulnerable data are analyzed, stored and processed. That's important to underline, HDFS does not have access to decoded data, HDFS is only managing the data. The only authorized user can see unencrypted data.

But on the other hand, HDFS encryption puts another layer of complexity and should be managed carefully. The model is very flexible because not all data requires such a high level of protection. HDFS allows designing a "safety zone" where sensible data are encrypted and "standard zones" where data are stored in a normal way. 

## Install Ranger KMS

### Installation
Ranger Key Management System (KMS) is an extension to Ranger and allows administering cryptographic keys used for data encryption and decryption.

Installing Ranger KMS using Ambari Wizard is very straightforward.
https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.0.1/installing-ranger-kms/content/installing_the_ranger_key_management_service.html

### Ranger KMS WEB/UI

