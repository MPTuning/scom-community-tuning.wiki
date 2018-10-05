### Collection View
Represents a view under the 'Community Tuning Report' pane that sorts the currently active overrides based on the Override Collection that they originated from.

### Community Tuning
Community Tuning can refer to the SCOM Community Tuning project as a whole, as well as the UI pane with the name 'Community Tuning.'

### Community Tuning Report
The second pane under the 'Management Pack Tuning [Community]' group in the administration tab.  The Community Tuning Report pane allows you to view all of the currently applied Override Collections; breaking down the information by Collection, Target, and Scope.

### Configuration drift
Configuration drift is the comparison of the overrides detailed in the Override Collection and currently applied in the Management Group.  The configuration drift status is visible on the Community Tuning pane as well as in the group and instance detail views.

### CSV file
References to the CSV indicate the flat file that is used to store the override information for the Override Collection(s).  See [CSV File Format](Csv-File-Format) for more information on the data contained within the file.

### DiscoveryOnly
DiscoveryOnly is an Override Level that is included in all Override Collection entries, it is not stored within the CSV file but is generated at runtime.
The DiscoveryOnly Override Level turns off all workflows except for Discoveries.  Overrides are note placed on Dependency or Roll-Up Monitors.

### Global targeting
Globally targeted overrides are applied at the SCOM Class level.  Unless conflicting overrides are present all overrides at this level will impact every class instance (discovered object the rule/monitor targets) in your Management Group.
 
### Group targeting
Targeting overrides at SCOM object groups is the recommended behavior

### Instance targeting
### Metadata file
### MPDefault
### not set
### Override Collection
### Override Level
### Override Pack
### Override Set
### Parameter
### Scope
### Scope View
### Target View
### Targeted Groups
### Targeted Instances
### Workflow
