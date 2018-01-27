# IK
```
string $sel[] = `ls -sl` ;
for($i=0;$i<size($sel);$i++){
    curve -d 1 -p -0.25 0.25 0.25 -p -0.25 -0.25 0.25 
    -p -0.25 -0.25 -0.25 -p -0.25 0.25 -0.25 
    -p -0.25 0.25 0.25 -p 0.25 0.25 0.25 
    -p 0.25 0.25 -0.25 -p -0.25 0.25 -0.25 
    -p -0.25 -0.25 -0.25 -p 0.25 -0.25 -0.25 
    -p 0.25 0.25 -0.25 -p 0.25 0.25 0.25 
    -p 0.25 -0.25 0.25 -p 0.25 -0.25 -0.25 
    -p -0.25 -0.25 -0.25 -p -0.25 -0.25 0.25 
    -p 0.25 -0.25 0.25 -p 0.25 0.25 0.25 
    -p -0.25 0.25 0.25 -p -0.25 -0.25 0.25 
    -k 0 -k 1 -k 2 -k 3 -k 4 -k 5 -k 6 -k 7 -k 8 
    -k 9 -k 10 -k 11 -k 12 -k 13 -k 14 -k 15 -k 16 -k 17 -k 18 -k 19 
    -n ($sel[$i]+"Con");

    group -n ($sel[$i]+"ConGrp") ;
    select -r ($sel[$i]) ;
    select -add ($sel[$i]+"ConGrp") ;
    delete `pointConstraint` ;
    select -r ($sel[$i]) ;
    select -add ($sel[$i]+"Con") ;
    parent;
};
```
# FK
```
string $bonName[]=`ls -sl`;
for($i=0;$i<size($bonName);$i++){
    circle -ch 0 -o on -nr 1 0 0 -r 0.5 -n ($bonName[$i]+"Con");
    group -n ($bonName[$i]+"ConGrp");
    
    select -r ($bonName[$i]);
    select -add ($bonName[$i]+"ConGrp");
    delete `parentConstraint`;
    
    select -r ($bonName[$i]+"Con");
    select -add ($bonName[$i]);
    parentConstraint;
}
```