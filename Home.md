**To get this running on your local machine for developing:**

$git clone https://github.com/Haikuch/phpbb_osm  

$cd phpbb_osm/phpBB  
$composer install  _OR_  $./composer.phar install  

open localhost/phpbb_osm/phpBB (or whatever)  
start installation  

after installation delete the install folder and make git not to track the deletion  
$rm -rf phpbb_osm/phpBB/install  
$git ls-files --deleted -z | git update-index --assume-unchanged -z --stdin  

edit phpbb_osm/.gitignore if you want to commit changes on styles  
/phpBB/styles/* --> #/phpBB/styles/*  

Then you need to install the styles:  
ACP/customize/install Styles

And make them default:  
ACP/general/Board settings/Board style  
(better activate overwriting here)