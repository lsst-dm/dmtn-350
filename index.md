# Setting up Butler for (Full) DP2

```{abstract}
This tech note describes how to setup a LSST Butler at iDAC to be used with the Rubin Data Preview 2.
```

## Prepare a Postgres DB

Setup a Postgres DB with a recent version of Postgres such as 17.5. Extension
`btree_gist` needs to be activated using the following command

```
CREATE EXTENSION IF NOT EXISTS btree_gist;
```

By default, butler will look at `$HOME/.lsst/postgres-credentials.txt` for 
credentials to access the database. This file should be owned by the user running
the butler command, or accessing butler via python, should have permission
600 or 400, and should have line like:

```
192.168.0.100:5432:lsstdb1:my_db_account:my_db_account_credential
```

For iDACs that need to use a read-only DB account, and/or use a account name
other than `rubin`, see section `Database account` below.

## The file layout of DP2 data

Under the iDAC storage path where DP2 data are transferred (we refer this directory
as \<rootDir\>), there should be at least three directories: `dp2`, `raw` and `ancillary`.

- `dp2` is where most of the DP2 products are stored
  - `dp2/etc/f-dp2-db-export.tgz` is a tar ball of parquet files, exported from the
     full DP2 database at the USDF. 
- `raw` contains two data types: `raw` and `refcats`, in their respective directories.
- `ancillary` contains the calibration data


## Import Butler DB

Untar the above `f-dp2-db-export.tgz` to a local storage. We will refer this directory
as \<dp2-export\>.

The following command will use `butler_transfer` to import those parquet files to
the butler database. At this point, DO NOT set up the LSST pipelines stack – it will
interfere with the `uv` package manager used by `butler_transform`.

```
# Install the package manager used by butler_transform
pip install uv
# Check out the butler_transform repository
git clone https://github.com/lsst-dm/butler_transform.git
cd butler_transform
# This will be 1.1.0 instead tickets/DM-55636 after the PR merges down
git checkout 1.1.0
```

### Update path mapping function

File paths will be stored to the database relative to your butler repo.
Alse see the `buter.yaml` below. 

To do so, you will need to modify mapping function `_map_files_for_usdf` by editing
`butler_transform/python/lsst/butler_transform/releases/dp2/_datastore_map.py`. 
The new function should look like 

```
def _map_files_for_usdf(rows: Sequence[DatastoreNameAndPath]) -> None:
    for row in rows:
        """ This path layour follows the file layout in RSE"""
        row["datastore_name"] = USDF_DATASTORE_NAME

        # The paths are absolute URIs to the files at USDF.  If you needed to
        # modify these, you could do something like:
        # row["path"] = row["path"].replace("file:///sdf/group/rubin/repo/dp2_prep", "file:///something_else")
        path = row["path"]
        if path.startswith("file:///sdf/group/rubin/repo/dp2_prep"):
            # `dp2` category
            row["path"] = path.replace(
                "file:///sdf/group/rubin/repo/dp2_prep",
                "dp2",
                1,
            )
        elif path.startswith(
            "file:///sdf/data/rubin/rses/lsst/butlerdisk/rucio/repo/ancillary/LSSTCam/calib"
        ):
            # `calib` category
            row["path"] = path.replace(
                "file:///sdf/data/rubin/rses/lsst/butlerdisk/rucio/repo/ancillary/LSSTCam/calib",
                "ancillary/LSSTCam/calib",
                1,
            )
        elif path.startswith("file:///sdf/data/rubin/shared/refcats"):
            # `refcats` category
            row["path"] = path.replace(
                "file:///sdf/data/rubin/shared/refcats",
                "raw/refcats",
                1,
            )
        elif path.startswith("file:///sdf/data/rubin/lsstdata/offline/instrument/LSSTCam"):
            # `raw` category
            row["path"] = path.replace(
                "file:///sdf/data/rubin/lsstdata/offline/instrument/LSSTCam",
                "raw/LSSTCam",
                1,
            )
        else:
            raise ValueError(f"path starting with an unexpected prefix {path}")
```

### Import the DB

Run the following command:

```
uv run python -m lsst.butler_transform.releases.dp2.import_dp2 --file-map usdf \
    <dp2-export> schema_name postgresql://192.168.0.100:5432/lsstdb1
```

- `--file-map usdf`: This tells `butler_transform` to use the mapping function above.
- `schema_name`: Postgres schema name to use for the imported Butler repository. The
   schema name will be used in the `butler.yaml` file when creating the butler repo.
   Avoid using hyphen (`-`) in the schema name.


## Create Butler Repo

The next step is to create a `<rootDir>/butler.yaml` file. If you are using relative
path ingestion, create a file like this:

```
datastore:
  cls: lsst.daf.butler.datastores.chainedDatastore.ChainedDatastore
  datastores:
    - cls: lsst.daf.butler.datastores.fileDatastore.FileDatastore
      records:
        table: dp2_datastore_records
      root: <butlerRoot>
registry:
  db: postgresql://192.168.0.100:5432/lsstdb1
  managers:
    attributes: lsst.daf.butler.registry.attributes.DefaultButlerAttributeManager
    collections: lsst.daf.butler.registry.collections.synthIntKey.SynthIntKeyCollectionManager
    datasets: lsst.daf.butler.registry.datasets.byDimensions.ByDimensionsDatasetRecordStorageManagerUUID
    datastores: lsst.daf.butler.registry.bridge.monolithic.MonolithicDatastoreRegistryBridgeManager
    dimensions: lsst.daf.butler.registry.dimensions.static.StaticDimensionRecordStorageManager
    opaque: lsst.daf.butler.registry.opaque.ByNameOpaqueTableStorageManager
  namespace: schema_name
```

If your `butler.yaml` is stored in a webdav store, you will need to setup environment
variable `LSST_RESOURCES_WEBDAV_CONFIG`, pointing to a yaml config file. For more
detail, refers to https://pipelines.lsst.io/modules/lsst.resources/dav.html

### Database account

For iDACs using a DB account name other than `rubin`, modify `butler.yaml` to include
the new DB account name like the following:

```
  db: postgresql://<my_db_account>@192.168.0.100:5432/lsstdb1
```

(Don't foreget to also update the credential file `$HOME/.lsst/postgres-credentials.txt`)

A plain read-only DB accont is not sufficient to work with butler. The following 
adjustment will be needed to that read-only DB account

```
GRANT USAGE ON SCHEMA <schema_name> TO <my_db_account>;
GRANT SELECT ON ALL TABLES in SCHEMA <schema_name> TO <my_db_account>;
ALTER DEFAULT PRIVILEGES IN SCHEMA <schema_name> GRANT SELECT ON TABLES TO <my_db_account>;
```
