##  Commands to format datapackage to correct format:

Replace single- with double-quotes:

`sed "s/'/\"/g" oed_scalar.csv > oed_scalar_new.csv`

Change timeseries seperator from ";" to "," (only valid if series is 12th column and has 8782 values):

`awk -F\; '{for (i=1;i<=NF;i++) printf "%s%s",$i,(i==NF?ORS:((i<12 || i>8794)?";":","))}' oed_timeseries.csv  > oed_timeseries_new.csv`