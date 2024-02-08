## Import proxy

# string root = chs('root_proxy_path');


//Import different plants cache

string elemlist[] = {'plant_A','plant_B','plant_C','plant_D','plant_E'};

string elem = elemlist[i@variant];
 


//Import cache frame number

string framenum = sprintf("%03d", @Frame);   //return frame num into $F3 format



 //Import Proxy path

s@instancefile = root + elem + '/' + elem + '.' + framenum  + '.rs' ;
