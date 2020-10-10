To run many images, we generally start from a ZTFQuery:
```python
from ztfquery import query
zquery = query.ZTFQuery()
zquery.load_metadata(your_query)
```

Then instanciate a ZiffCollection object by specifying if you want to group by quadrants, ccd, filters etc. To fit one psf model per quadrant per filter per exposure, the command is:
```python
from ziff.ziff import ZiffCollection
z = ZiffCollection.from_query(zquery, groupby = ['fid','ccdid','filefracday','qid'], load_default_cat = False, build_default_cat = False)
```
At this stage, you don't want to build default_cat on the fly because it will take too long.

Next step is to store the list of images into a txt file:
```python
z.to_file(whatever_path)
```
In the file there is a list of images, each line has images corresponding to one `Ziff` object (e.g. four images if you set `groupby = ['fid','ccdid','filefracday']`). We can now run the `run_ccd` script provided.

```bash
qsub -cwd -P P_ztf -l h_rss=2G -l sps=1 run_ccd.py  --rows 0 --filename whatever_path --shapes 1 --run 1 --make_cats 1 --plot 1 --interp_order 4 --nstars 2000 --shape_nstars 5000
```

or even do a loop over a group of `Ziff` objects:
```bash
GROUP_BY=4
file=...
echo $file
a=($(wc $file))
lines=${a[0]}
echo $lines
loops=$((lines / GROUP_BY))
echo $loops
for i in `seq 0 $loops`;
do
    echo $i
    rows=`seq $((i * GROUP_BY)) $(((i+1) * GROUP_BY - 1))`
    echo $rows
    qsub -cwd -P P_ztf -l h_rss=2G -l sps=1 run_ccd.py  --rows $rows --filename $file --shap
es 1 --run 1 --make_cats 1 --plot 1 --interp_order 4 --nstars 2000 --shape_nstars 5000
done
```