This article contains tips on how to access MongoDB using Python3

# Links

## H2O
https://github.com/h2oai/driverlessai-recipes/blob/master/data/databases/create_dataset_from_mongodb_collection.py

https://docs.h2o.ai/h2o/latest-stable/h2o-docs/downloading.html

## PyMongo

https://pymongo.readthedocs.io/en/stable/tutorial.html

# Prerequisites

## Local Python3

> sudo pip3 install pandas<br>
> sudo pip3 install matplotlib<br>
> sudo pip3 install pymongo<br>
> sudo pip3 install datatable<br>

> sudo pip3 install -f https://docs.h2o.ai/h2o/latest-stable/h2o-docs/downloading.html h2o

## Jupyter

The prerequisites required depends on the Jupyter image used. If necessary, load them using !conda command

> import sys<br>
> !conda install --yes --prefix {sys.prefix} pymongo

## Load MongoDB collection

