We have created R functions for use with RHESSys output. An R package containing function to use with RHESSys can be accessed here 
https://github.com/RHESSys/RHESSysIOinR    
There are some functions listed below that were specifically created for dealing with RHESSys output.    
Alternative to installing the RHESSysIOinR package, copy and paste these functions into your R workspace.

<a name="top"></a>    
1. [mkdate](#make-date-r-function) : Make Date R Function (required to run readin_rhessys_output)    
2. [cal.wyd](#calculate-water-year-day-r-function) : Calculate Water Year Day R Function (required to run readin_rhessys_output)    
3. [readin_rhessys_output](#readin-rhessys-output-r-function) : Read In RHESSys Output R Function    
4. [rhessys_diff](#rhessys-difference-r-function) : Calculate Difference R Function    
5. [watbal](#basin-daily-water-balance-r-function) : Calculate the Basin Daily Water Balance

## Make Date R function    
mkdate = function(x) {    
x$date = as.Date(paste(x$year, x$month, x$day, sep="-"))    
x$wy = ifelse(x$month >=10, x$year+1, x$year)    
x$yd = as.integer(format(as.Date(x$date), format="%j"))    
x$wyd = cal.wyd(x)    
x    
}    

[Back to the top](#top)
***
## Calculate Water Year Day R function    
cal.wyd =    
function(x) {    
        tmp = aggregate(x$yd, by=list(x$year), max)    
        colnames(tmp) = c("year","n")    
        tmp$year = as.integer(as.character(tmp$year))    
        x$wyd=0    
        tmp2 = subset(tmp, tmp$n == 365)    
        new = ifelse( (x$year %in% tmp2$year), ifelse(x$yd >= 274,x$yd-273, x$yd+91), ifelse(x$yd >=275, x$yd-274, x$yd+92))    
        new    
}    

[Back to the top](#top)
***
## Readin RHESSys Output R function    
readin_rhessys_output = function(pre,b=1,c=0,z=0,p=0,h=0,g=1, wy=1)  {    

bd=NULL; bdg=NULL; cd=NULL; cdg=NULL; zd=NULL; zdg=NULL; pd=NULL; pdg=NULL    
bd.wy=NULL; bdg.wy=NULL; cd.wy=NULL; cdg.wy=NULL; zd.wy=NULL; zdg.wy=NULL; pd.wy=NULL; pdg.wy=NULL;    
bd.wyd=NULL; bdg.wyd=NULL; cd.wyd=NULL; cdg.wyd=NULL; zd.wyd=NULL; zdg.wyd=NULL; pd.wyd=NULL; pdg.wyd=NULL;    
hd=NULL; hdg=NULL; hd.wy=NULL; hdg.wy=NULL; hdg.wyd=NULL; hd.wyd=NULL;    

if (b==1) {    
nme = sprintf("%s_basin.daily",pre)    
bd = read.table(nme, header=T)    
bd$et = bd$trans+bd$evap    
bd$unfilled_cap = bd$sat_def-bd$unsat_stor-bd$rz_storage    
bd=mkdate(bd)    
if (wy==1) {    
bd.wy = aggregate(bd, by=list(bd$wy), mean)    
bd.wyd = aggregate(bd, by=list(bd$wyd), mean)    
tmp = aggregate(bd$snowpack, by=list(bd$wy), max)    
bd.wy$pkswe = tmp$x    
}    
if (g==1) {    
nme = sprintf("%s_grow_basin.daily",pre)    
bdg = read.table(nme, header=T)    
bdg=mkdate(bdg)    

porosity = bd$sat_def/bd$sat_def_z    
bd$veg_awc =    
ifelse((bdg$root_depth < bd$sat_def_z),    
porosity*(bd$sat_def_z-bdg$root_depth ) + bd$rz_storage, bd$rz_storage)    

if (wy==1) {    
bdg.wy = aggregate(bdg, by=list(bdg$wy), mean)    
bdg.wyd = aggregate(bdg, by=list(bdg$wyd), mean)    
}    
}    
}    
if (z==1) {    
nme = sprintf("%s_zone.daily",pre)    
zd = read.table(nme, header=T)    
zd=mkdate(zd)    
if (wy==1) {    
zd.wy = aggregate(zd, by=list(zd$wy), mean)    
zd.wyd = aggregate(zd, by=list(zd$wyd), mean)    
}    
if (g==1) {    
nme = sprintf("%s_grow_zone.daily",pre)    
zdg = read.table(nme, header=T)    
zdg=mkdate(zdg)    
if (wy==1) {    
zdg.wy = aggregate(zdg, by=list(zdg$wy), mean)    
zdg.wyd = aggregate(zdg, by=list(zdg$wyd), mean)    
}    
}    
}    


if (h==1) {    
nme = sprintf("%s_hillslope.daily",pre)    
hd = read.table(nme, header=T)    
hd=mkdate(hd)    
if (wy==1) {    
hd.wy = aggregate(hd, by=list(hd$wy), mean)    
hd.wyd = aggregate(hd, by=list(hd$wyd), mean)    
}    
if (g==1) {    
nme = sprintf("%s_grow_hillslope.daily",pre)    
hdg = read.table(nme, header=T)    
hdg=mkdate(hdg)    
if (wy==1) {    
hdg.wy = aggregate(hdg, by=list(hdg$wy), mean)    
hdg.wyd = aggregate(hdg, by=list(hdg$wyd), mean)    
}    
}    
}    
if (c==1) {    
nme = sprintf("%s_stratum.daily",pre)    
cd = read.table(nme, header=T)    
nme = sprintf("%s_stratum.daily",pre)    
cd=mkdate(cd)    
if (wy==1) {    
cd.wy = aggregate(cd, by=list(cd$wy), mean)    
cd.wyd = aggregate(cd, by=list(cd$wyd), mean)    
}    
if (g==1) {    
nme = sprintf("%s_grow_stratum.daily",pre)    
cdg = read.table(nme, header=T)    
cdg=mkdate(cdg)    
cdg$woodc = cdg$live_stemc+cdg$dead_stemc+cdg$live_crootc + cdg$dead_crootc    
cdg$plantc = cdg$woodc+cdg$frootc+cdg$leafc    

if (wy==1) {    

cdg.wy = aggregate(cdg, by=list(cdg$wy), mean)    
cdg.wyd = aggregate(cdg, by=list(cdg$wyd), mean)    
tmp = aggregate(cdg$cpool, by=list(cdg$wy), min)    
cdg.wy$mincpool = tmp$x    
cdg.wy$mincpoolp = tmp$x/cdg.wy$plantc*100.0    
}    
}    
}    
if (p==1) {    
nme = sprintf("%s_patch.daily",pre)    
pd = read.table(nme, header=T)    
pd=mkdate(pd)    
if (wy==1) {    
pd.wy = aggregate(pd, by=list(pd$wy), mean)    
pd.wyd = aggregate(pd, by=list(pd$wyd), mean)    
}    
if (g==1) {    
nme = sprintf("%s_grow_patch.daily",pre)    
pdg = read.table(nme, header=T)    
pdg=mkdate(pdg)    
if (wy==1) {    
pdg.wy = aggregate(pdg, by=list(pdg$wy), mean)    
pdg.wyd = aggregate(pdg, by=list(pdg$wyd), mean)    
}    
}    
}    

a=list(    
bd=bd, bdg=bdg, bd.wy=bd.wy, bdg.wy=bdg.wy, bd.wyd=bd.wyd, bdg.wyd=bdg.wyd,    
hd=hd, hdg=hdg, hd.wy=hd.wy, hdg.wy=hdg.wy, hd.wyd=hd.wyd, hdg.wyd=hdg.wyd,    
zd=zd, zdg=zdg, zd.wy=zd.wy, zdg.wy=zdg.wy, zd.wyd=zd.wyd, zdg.wyd=zdg.wyd,    
pd=pd, pdg=pdg, pd.wy=pd.wy, pdg.wy=pdg.wy, pd.wyd=pd.wyd, pdg.wyd=pdg.wyd,    
cd=cd, cdg=cdg, cd.wy=cd.wy, cdg.wy=cdg.wy, cd.wyd=cd.wyd, cdg.wyd=cdg.wyd)    

return(a)    
}    

[Back to the top](#top)
***
## RHESSys Difference R function    
rhessys_diff = function(a, b) {    

bd = b$bd-a$bd    
bdg = b$bdg-a$bdg    
bdg.wy = b$bdg.wy-a$bdg.wy    
bdg.wyd = b$bdg.wyd-a$bdg.wyd    
bd.wy = b$bd.wy-a$bd.wy    
bd.wyd = b$bd.wyd-a$bd.wyd    

hd = b$hd-a$hd    
hdg = b$hdg-a$hdg    
hd.wy = b$hd.wy-a$hd.wy    
hd.wyd = b$hd.wyd-a$hd.wyd    
hdg.wy = b$hdg.wy-a$hdg.wy    
hdg.wyd = b$hdg.wyd-a$hdg.wyd    

zd = b$zd-a$zd    
zdg = b$zdg-a$zdg    
zd.wy = b$zd.wy-a$zd.wy    
zd.wyd = b$zd.wyd-a$zd.wyd    
zdg.wy = b$zdg.wy-a$zdg.wy    
zdg.wyd = b$zdg.wyd-a$zdg.wyd    

pd = b$pd-a$pd    
pdg = b$pdg-a$pdg    
pd.wy = b$pd.wy-a$pd.wy    
pd.wyd = b$pd.wyd-a$pd.wyd    
pdg.wy = b$pdg.wy-a$pdg.wy    
pdg.wyd = b$pdg.wyd-a$pdg.wyd    

cd = b$cd-a$cd    
cdg = b$cdg-a$cdg    
cd.wy = b$cd.wy-a$cd.wy    
cd.wyd = b$cd.wyd-a$cd.wyd    
cdg.wy = b$cdg.wy-a$cdg.wy    
cdg.wyd = b$cdg.wyd-a$cdg.wyd    
res=list(    
bd=bd, bdg=bdg, bd.wy=bd.wy, bdg.wy=bdg.wy, bd.wyd=bd.wyd, bdg.wyd=bdg.wyd,    
hd=hd, hdg=hdg, hd.wy=hd.wy, hdg.wy=hdg.wy, hd.wyd=hd.wyd, hdg.wyd=hdg.wyd,    
zd=zd, zdg=zdg, zd.wy=zd.wy, zdg.wy=zdg.wy, zd.wyd=zd.wyd, zdg.wyd=zdg.wyd,    
pd=pd, pdg=pdg, pd.wy=pd.wy, pdg.wy=pdg.wy, pd.wyd=pd.wyd, pdg.wyd=pdg.wyd,    
cd=cd, cdg=cdg, cd.wy=cd.wy, cdg.wy=cdg.wy, cd.wyd=cd.wyd, cdg.wyd=cdg.wyd)    

return(res)    
}    


aggregate.clean = function (x, use, func)    
{    
    ncolx = ncol(x)    
    nvar = length(use)    
    tmp = aggregate(x, by = use, func)    
    tmp = tmp[, c((nvar + 1):(ncolx + nvar), seq(from = 1, to = nvar))]    
    tmp    
}    

[Back to the top](#top)
***

### BASIN DAILY WATER BALANCE R FUNCTION    
PASTE THE COMMANDS BELOW IN R TO CREATE THE WATER BALANCE FUNCTION    
watbal = function(rb) {    
rb$watbal.tmp=with(rb,precip-streamflow-trans-evap)    
rb$sd=with(rb,sat_def-rz_storage-unsat_stor)    
tmp=diff(rb$sd)    
tmp=c(0,tmp)    
rb$sddiff=tmp    
tmp=diff(rb$snowpack)    
tmp=c(0,tmp)    
rb$snodiff=tmp    
tmp=diff(rb$detention_store)    
tmp=c(0,tmp)    
rb$detdiff=tmp    
tmp=diff(rb$litter_store)    
tmp=c(0,tmp)    
rb$litdiff=tmp    
tmp=diff(rb$canopy_store)    
tmp=c(0,tmp)    
rb$candiff=tmp    
tmp=diff(rb$gw.storage)    
tmp=c(0,tmp)    
rb$gwdiff=tmp    
rb$watbal=with(rb,watbal.tmp+sddiff-snodiff-detdiff-litdiff-candiff-gwdiff)    
rb    
}    


To use this function in an R data set:        
If your basin daily output is called (for example) "bd" type "bd=watbal(bd)".        
This will add a number of fields to your basin daily output file, the last of which will be called "watbal". This is your water balance error. You should see a minor numerical error here even if your water balances (on the order of 10^-6). If your watbal values are negative then water inputs are less than water outputs, and vice versa.

#### PATCH DAILY WATER BALANCE FUNCTIONS    
NOTES:        
(1) Before you run the water balance script below, you must have added a "rain" column to your patch daily output data that contains the patch-specific precipitation. Be careful to add the right precip values if your worldfile uses multiple base stations, isohyets, or a precip lapse rate.        
(2) These scripts will not work if you have multiple stratums.        
TO RUN:        
(1) In order to run this routine, you need to have brought into R a patch daily output file (pd) and have added a rain field and also have brought in a canopy (stratum) daily output file (sd).        
(2) Copy and paste into R the water balance and multipatch run functions below (i.e., all the R commands below)        
(3) If you only have a single patch and a single canopy, you can run the watbal function as-is. For example, if your patch output is called "pd" and your canopy stratum output is called "sd" then type:
        
    rp=pwatbal(pd,sd)            
This will add a number of fields to your patch output file, the last of which will be called "watbal". This is your water balance error. You should see a minor numerical error here even if your water balances (on the order of 10^-6). If your watbal values are negative then water inputs are less than water outputs, and vice versa.        
(4) If you have multiple patches with only a single stratum per patch, you need to run a different script to loop through patches individually, call the water balance function, then write the output. For example, if your patch output is called "pd" and your canopy stratum output is called "sd", and you want the water balance output written to a table called "out", then you would type:     
   
    out=pwatbalmult(rp,rc)        
This creates a new output table, called "out" in this example, that contains date fields and a single column for each patch with the water balance error for that patch (called "P345","P578","P900", etc. where the field label number matches the patch ID). You might see a minor numerical error here even if your water balances (on the order of 10^-6). If your watbal values are negative then water inputs are less than water outputs and vice versa.        
Note that this may take a long time to run if you have many patches; better to run on a single patch or a single hillslope than a full basin.

#### PASTE THE FOLLOWING COMMANDS INTO R FOR THE PATCH WATER BAL FUNCTION    
pwatbal = function(qp,qc) {    
qp$watbal.tmp=with(qp,rain+Qin-Qout-trans_sat-trans_unsat-evap-evap_surface-soil_evap)    
qp$sd=with(qp,sat_def-rz_storage-unsat_stor)    
tmp=diff(qp$sd)    
tmp=c(0,tmp)    
qp$sddiff=tmp    
tmp=diff(qp$snow)    
tmp=c(0,tmp)    
qp$snodiff=tmp    
tmp=diff(qp$detention_store)    
tmp=c(0,tmp)    
qp$detdiff=tmp    
tmp=diff(qp$litter.rain_stor)    
tmp=c(0,tmp)    
qp$litdiff=tmp    
tmp=diff(qc$rain_stored+qc$snow_stored)    
tmp=c(0,tmp)    
qp$candiff=tmp    
qp$watbal=with(qp,watbal.tmp+sddiff-snodiff-detdiff-litdiff)    
qp    
}    

#### PASTE THE FOLLOWING COMMANDS INTO R FOR THE MULTIPATCH RUN FUNCTION    
pwatbalmult = function(rp,rc) {    
pids=unique(rp$patchID)    
tmp=subset(rp,rp$patchID==pids[1])    
wbp=tmp[c("day","month","year")]    
wbp=mkdate(wbp)    
n=ncol(wbp)+1    
for (i in pids) {    
tmpp=subset(rp,rp$patchID==i)    
tmpc=subset(rc,rc$patchID==i)    
tmpp=pwatbal(tmpp,tmpc)    
wbp[,n]=tmpp$watbal    
names(wbp)[c(n)]=paste("P",i,sep="")    
n=n+1    
}    
wbp    
}    

#### RESAMPLE EXISTING RHESSys METEOROLOGICAL DATA    
read RHESSys climate data (you can use the read_rhessys_met script) into an R data file, for this example we call this new R object "clim"    
you will also need to run the R script mkdate on the R object "clim" so all of the needed columns are included in the R object    
clim = read_rhessys_met("../../clim/sage")    
clim=mkdate(clim)    
note: you must have complete calendar years or water years (depending on which you will use) for selection    
if years are not complete - get rid of incomplete years (you can use subset, i.e.: clim = subset(clim, clim$wy > 1953), this would get rid of first year 1953 if it didn't include a full wateryear    
this may occur at beginning and end of the record    
orig = unique(clim$wy)    
nyrs = length(orig)    
determine when leap years are    
dyrs = aggregate(clim$wyd, by=list(clim$wy), max)    
colnames(dyrs) = c("wyd","nday")    
leaps = subset(dyrs, dyrs$nday>365)    
initialize a vector called "new" of years that you want climate for    
you can make this however you want    
here we show how to randomly sample from original years    
new = sample(orig, replace=T, size=nyrs)    
another possibility you could repeat the same year n times    
my new clim sequence was a data frame, so i adjust the for loop below    
new = rep(2000, times=nyrs)    
or repeat the 5 wettest years    
clim.wy = aggregate(clim, by=list(clim$wy), mean)    
idx = order(clim.wy$rain)    
tmp = clim.wy$wy[idx[1:5]]    
new = rep(tmp, times=ceiling(nyrs/5))    
initialize clim.new which will be your new climate sequence    
clim.new=clim    
clim.new[,]=0    
clim$place = seq(from=1, to=length(clim$year))    
startr=1    
for (i in 1:(length(dyrs$wy)) ) {    
cyr = new[i] # checks what yr for var seq(?)    
tmpn = subset(clim,clim$wy==cyr) # extracts that var/new yr f/orig clim    
lnn = nrow(tmpn) # n days in extracted yr (leap?)    
oyr = orig[i] # checks what year for orig seq    
tmpo = subset(clim, clim$wy==oyr) # extracts that "in seq" yr f/orig clim    
lno = nrow(tmpo) # n days in orig yr (leap?)    
if (lno > lnn) # compare nday in orig clim to extr clim    
tmpn = rbind(tmpn, tmpo[lnn,]) # add last day (9/30) of old to new if leap    
if (lnn > lno)    
tmpn = tmpn[1:lno,]    
endr=startr+lno-1 # which row to insert year in clim.new    
clim.new[startr:endr,] = tmpn # insert extracted year into clim.new    
startr=endr+1 # tally row count by number of days    
done = i # useful for debugging    
}

now lets write out the met variables in RHESSys format    
this could be extended if there are optional met inputs    
we use dates from the ORIGINAL clim sequence here since we want the start date of the artificial sequence to be the same    
header = sprintf("%d %d %d %d", clim$year[1], clim$month[1], clim$day[1], 1)    
write(header, "../clim/new.tmax")    
write.table(clim.new$tmax, file="../clim/new.tmax", append=T, col.names=F, row.names=F, quote=F)    
write(header, "../clim/new.tmin")    
write.table(clim.new$tmin, file="../clim/new.tmin", append=T, col.names=F, row.names=F, quote=F)    
mkdate changes precip to mm so change back by /1000    
write(header, "../clim/new.rain")    
write.table(clim.new$rain/1000, file="../clim/new.rain", append=T, col.names=F, row.names=F, quote=F)    

***

### UPDATE A WORLDFILE FOR COMPATIBILITY WITH RHESSYS VERSION 5.14

Rhessys versions 5.14 + require an additional state variable for the fraction of litter cover. To add this state variable line to an existing worldfile so you can use it with the newer version, you must apply the following awk script. Create a text file with the following commands, call it add_litfrac_lines.awk:

{a=0;}
($2 == "snowpack_energy_deficit") {printf("%f	%s\n%f	%s\n",$1,$2,1.0,"litter.cover_fraction"); a=1;}
(a == 0) {printf("%s	%s\n",$1,$2);}

To apply to an existing worldfile and create a new worldfile compatible with rhessys5.14, type the following command:

awk -f add_litfrac_lines.awk < worldfile_to_change > new_worldfile_name    