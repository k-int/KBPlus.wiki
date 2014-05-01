This page details the process of configuring CI with Hudson for KBPlus. The automation will include building KBPlus and running unit and functional tests. 

## Prerequisites
GVM installed and available to hudson
Grails version required for KBPlus installed through GVM
fvfb hudson plugin installed. Tool must be installed on system too (available through apt-get install Xvfb) 

# Create Hudson List view for KBPlus jobs
1. Go to Hudson home and click the + on Jobs status list view (~/newView)
2. Type name and select List View. 
3. Use regular expresion to filter jobs, something like (KB.*).* will filter all the jobs starting with KB

# Create Build Job

1. Now that we have our list view click New Job (~/view/All/newJob), typea name starting with KB and leave the default option "Build a free-style software job"
2. In the job configuration screen, under Source Code Management select git and enter "https://github.com/k-int/KBPlus.git". 
3. Click on 'Advanced' button (above 'Repository Browser' not on Git) and check 'Skip internal tag'.
4. Under 'Build Triggers' select Poll SCM and enter a desired interval from checking repo for changes (0 * * * * will check every hour)
5. Under 'Build Environment' tick 'Abort the build if it's stuck' with a reasonable timeout, also 'Fail the build'
