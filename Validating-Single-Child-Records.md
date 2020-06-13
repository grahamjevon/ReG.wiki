If your dataset contains any single child records (e.g. A "Series" that contains only one "File"), the program will warn you. It will:
* Tell you how many single child records have been found per level
* Tell you the row numbers where these can be found in the original dataset (to help you manually validate the records)
* Export a subset of data containing containing just the single child records and their parents (to help you manually validate the records).