### Collection View
Represents a view under the 'Community Tuning Report' pane that sorts the currently active overrides based on the Override Collection that they originated from. See the [Community Tuning Report](Community-Tuning-Report-UI) page for details and examples.

### Community Tuning
Community Tuning can refer to the SCOM Community Tuning project as a whole, as well as the UI pane with the name 'Community Tuning.'

### Community Tuning Report
The second pane under the 'Management Pack Tuning [Community]' group in the administration tab.  The Community Tuning Report pane allows you to view all of the currently applied Override Collections; breaking down the information by Collection, Target, and Scope.

### Configuration Drift
Configuration drift is the comparison of the overrides detailed in the Override Collection and currently applied in the Management Group.  The configuration drift status is visible on the Community Tuning pane as well as in the group and instance detail views.

### CSV file
References to the CSV indicate the flat file that is used to store the override information for the Override Collection(s).  See [CSV File Format](Csv-File-Format) for more information on the data contained within the file.

### DiscoveryOnly
DiscoveryOnly is an Override Level that is included in all Override Collection entries, it is not stored within the CSV file but is generated at runtime.
The DiscoveryOnly Override Level turns off all workflows except for Discoveries.  Overrides are note placed on Dependency or Roll-Up Monitors.

### Global targeting
Globally targeted overrides are applied at the SCOM Class level.  Unless conflicting overrides are present all overrides at this level will impact every class instance (discovered object the rule/monitor targets) in your Management Group.
 
### Group targeting
Targeting overrides at SCOM object groups is the recommended behavior and helps to maintain the supportability of your management group.  The Community Tuning utilities can apply overrides to both sealed and unsealed groups, targeting any management packs.  The use of sealed groups provides more flexibility in the future to change and update the overrides.

### Instance targeting
Instance overrides are the most specific level available and will take precedence over both group and class level overrides.

### Metadata file
The metadata file is not required for operation of the Community Tuning utilities; it provides additional details about the override collection.  See the [Metadata File](Metadata-File) page for full details.

### MPDefault
MPDefault is an Override Level that is included in all Override Collection entries, it is generated at runtime using the defaults column in the CSV.
The MPDefault Override Level creates overrides set to the levels an un-tuned management pack would operate at.  Used in conjunction with a Global level of DiscoveryOnly you can essentially configure a management pack to operate on only one SCOM group.

### not set
The string value 'not set' is used in the UI in many places where a NULL value would be.  This is to indicate that no value or level is set for the indicated item.

### Override Collection
An Override Collection is a named set of workflows that have one or more available override values set in the flat CSV file format.  See full details at the [Override Collections](Override-Collections) page.

### Override Level
An override level is a key name for one set of override value columns from the Override Collection CSV.  The values within the override level make up the override set.  The [Override Levels](Override-Levels) page has additional details.

### Override Pack
The SCOM management pack which holds the workflow overrides.

### Override Set
A single set of override values from the Override Collection.

### Parameter
An overrideable workflow parameter

### Scope
Represents the degree to which the overrides are effective.  Available options are Global, Group, and Instance.

### Scope View
Represents a view under the 'Community Tuning Report' pane that sorts the currently active overrides based on the scope to which they apply.  See the [Community Tuning Report](Community-Tuning-Report-UI) page for details and examples.

### Target View
Represents a view under the 'Community Tuning Report' pane that sorts the currently active overrides based on the specific target that is overridden.  See the [Community Tuning Report](Community-Tuning-Report-UI) page for details and examples.

### Targeted Groups
Displayed in the 'Community Tuning' pane, this value indicates the number of groups that the Override Collection has been applied to.

### Targeted Instances
Displayed in the 'Community Tuning' pane, this value indicates the number of instances that the Override Collection has been applied to.

### Workflow
Workflows includes the group of common SCOM monitoring activities, including Rules, Monitors, Discoveries, Recoveries, and Diagnostics.