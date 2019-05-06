Companion to [#20](https://github.com/Korlimann/MixnJuice/issues/20)

Assuming PostgreSQL for now.

```SQL
CREATE TABLE Flavor (
    id / uuid / ?               INT / VARCHAR(size of UUID) -- primary key
  , vendor_id / vendor_uuid / ? INT / VARCHAR(size of UUID) -- reference to vendor table (foreign key?)
  , name                        VARCHAR(256) -- 64 or 128 might be enough
  , description                 TEXT
  , specific_weight / density   NUMERIC -- unit is mg/ml(?)
  , suggested_percentage        NUMERIC -- as suggested by the vendor
  , image_url / uri / href      TEXT -- link to vendor image?  or to a copy on our side?
  , flavor_url / uri / href     TEXT -- link to the flavor on the vendor site.  i don't like flavor here. what's better?
  , revision                    INT(?) -- unofficial changes to the ingredients can be tracked here.  not for V2
  , revision_remark(?)          TEXT -- some text explaining the revision.  formula changed etc.
  , revision_since              DATE -- since when did they manufacture this revision?
  , revision_until(?)           DATE -- until when did they manufacture this revision?
);

CREATE TABLE Flavor_i18n (
    flavor_id / flavor_uuid / ? INT / VARCHAR(size of UUID) -- reference to flavor table (foreign key?)
  , name                        VARCHAR(256)
  , description                 TEXT
  , language_code(?)            VARCHAR(?) -- en_us, de_de, ...
);
```

Open:
* Naming
* What did I miss?  What's too much?
* Should we (A) define the name, description etc. to always be in (american) English or (B) keep it in the language as given by the vendor?
* If we create a Flavor_i18n table, do we want to remove name & description from the Flavor table?