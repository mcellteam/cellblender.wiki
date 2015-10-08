The Data Model is supported hierarchically throughout the CellBlender code using our object-oriented design.

So the "top level" MCell object knows how to store and retrieve its own properties, and it then delegates those tasks to the subcomponents of the MCell object (molecule lists, reaction lists, etc). Those subcomponents (often lists) know how to store and retrieve their own properties and further delegate the storage/retrieval of their subcomponents to those subcomponents (individual molecules, individual reactions, etc). And those components might further delegate these tasks to their own subcomponents. The decision about delegation (or not) can be made by the designer of each component. So if the molecule component contains a list of subcomponents, those subcomponents could be stored and retrieved either directly by the molecule component or delegated. Delegation is encouraged, but the decision is up to the designer of each component.

The result of this hierarchical delegation tends to be dictionaries containing primitives, lists, and other dictionaries. This might be represented as:

    MCell = {
      MoleculeList = [
        Molecule = {
          Name = "A"
          DiffusionConstant = 1e-7
          Color = {
            Red = 1.0
            Green = 1.0
            Blue = 0.2
          }
        },
        Molecule = {
          Name = "B"
          DiffusionConstant = 0
          Color = {
            Red = 0.1
            Green = 1.0
            Blue = 0.3
          }
        }
      ]
    }

This dictionary is built (in code) by calling the "build_data_model_from_properties" function (method) included in each component and subcomponent in the MCell Property tree. The job of each "build_data_model_from_properties" function is to return a Python data structure (typically a dictionary) containing everything needed to represent that component or subcomponent. That function may, in turn, call the "build_data_model_from_properties" function of the subcomponents inside of itself (adding their returned values to its own dictionary).

Once constructed (and saved), this Data Model dictionary can be used to rebuild the CellBlender Property database. As expected, this is done (in code) by calling the "build_properties_from_data_model" function also included within each component. These functions accept a data model component (typically a dictionary) and create (or fill in) the CellBlender Properties for that component. This works fine as long as the data model itself has not changed. There's one more function named "upgrade_data_model" that handles cases where the data model itself has changed. This "upgrading" consists of a series of patches which transform the data model until it reaches the state needed to be compatible with the current version of the CellBlender addon. This is typically done through a series of "if" statements checking the locally defined version number of the data and then applying both the patch and the new version number when a match is found. This can be done repeatedly to stepwise modify any older version of the data model until it matches the currently running CellBlender.

These three functions ("build_data_model_from_properties", "build_properties_from_data_model", and "upgrade_data_model") perform the bulk of the work needed to support the Data Model within CellBlender. However, there is one other function that may be needed in some special cases called "check_properties_after_building". For most components, this function does nothing, but there may be cases where additional "cleanup" is needed after building the CellBlender Property database. When such cleanup is needed, it is placed in that function.

To make this more concrete, here are those four functions for the MCellReactionsListProperty:

    class MCellReactionsListProperty(bpy.types.PropertyGroup):
        reaction_list = CollectionProperty(
            type=MCellReactionProperty, name="Reaction List")
        active_rxn_index = IntProperty(name="Active Reaction Index", default=0)
        reaction_name_list = CollectionProperty(
            type=RxnStringProperty, name="Reaction Name List")
        # plot_command = StringProperty(name="", default="")

        def build_data_model_from_properties ( self, context ):
            print ( "Reaction List building Data Model" )
            react_dm = {}
            react_dm['data_model_version'] = "DM_2014_10_24_1638"
            react_list = []
            for r in self.reaction_list:
                react_list.append ( r.build_data_model_from_properties(context) )
            react_dm['reaction_list'] = react_list
            return react_dm

        @staticmethod
        def upgrade_data_model ( dm ):
            # Upgrade the data model as needed. Return updated data model or None if it can't be upgraded.
            print ( "------------------------->>> Upgrading MCellReactionsListProperty Data Model" )
            if not ('data_model_version' in dm):
                # Make changes to move from unversioned to DM_2014_10_24_1638
                dm['data_model_version'] = "DM_2014_10_24_1638"

            if dm['data_model_version'] != "DM_2014_10_24_1638":
                data_model.flag_incompatible_data_model ( "Error: Unable to upgrade MCellReactionsListProperty data model to current version." )
                return None

            if "reaction_list" in dm:
                for item in dm["reaction_list"]:
                    if MCellReactionProperty.upgrade_data_model ( item ) == None:
                        return None
            return dm

        def build_properties_from_data_model ( self, context, dm ):
            # Check that the data model version matches the version for this property group
            if dm['data_model_version'] != "DM_2014_10_24_1638":
                data_model.handle_incompatible_data_model ( "Error: Unable to upgrade MCellReactionsListProperty data model to current version." )
            while len(self.reaction_list) > 0:
                self.reaction_list.remove(0)
            if "reaction_list" in dm:
                for r in dm["reaction_list"]:
                    self.reaction_list.add()
                    self.active_rxn_index = len(self.reaction_list)-1
                    rxn = self.reaction_list[self.active_rxn_index]
                    rxn.init_properties(context.scene.mcell.parameter_system)
                    rxn.build_properties_from_data_model ( context, r )

        def check_properties_after_building ( self, context ):
            print ( "check_properties_after_building not implemented for " + str(self) )

Because MCellReactionsListProperty is essentially a list of reactions, these functions manage the data model of the list itself while delegating the storage and retrieval of each reaction to the reaction objects via the "for" loop. This is typical of MCell objects that are mostly lists.

Here are the 4 Data Model functions for the MCellReactionProperty itself:

        def build_data_model_from_properties ( self, context ):
            r = self
            r_dict = {}
            r_dict['data_model_version'] = "DM_2014_10_24_1638"
            r_dict['name'] = r.name
            r_dict['rxn_name'] = r.rxn_name
            r_dict['reactants'] = r.reactants
            r_dict['products'] = r.products
            r_dict['rxn_type'] = r.type
            r_dict['variable_rate_switch'] = r.variable_rate_switch
            r_dict['variable_rate'] = r.variable_rate
            r_dict['variable_rate_valid'] = r.variable_rate_valid
            r_dict['fwd_rate'] = r.fwd_rate.get_expr()
            r_dict['bkwd_rate'] = r.bkwd_rate.get_expr()
            variable_rate_text = ""
            if r.type == 'irreversible':
                # Check if a variable rate constant file is specified
                if r.variable_rate_switch and r.variable_rate_valid:
                    variable_rate_text = bpy.data.texts[r.variable_rate].as_string()
            r_dict['variable_rate_text'] = variable_rate_text
            return r_dict

        @staticmethod
        def upgrade_data_model ( dm ):
            # Upgrade the data model as needed. Return updated data model or None if it can't be upgraded.
            print ( "------------------------->>> Upgrading MCellReactionProperty Data Model" )
            if not ('data_model_version' in dm):
                # Make changes to move from unversioned to DM_2014_10_24_1638
                dm['data_model_version'] = "DM_2014_10_24_1638"

            # Check that the upgraded data model version matches the version for this property group
            if dm['data_model_version'] != "DM_2014_10_24_1638":
                data_model.flag_incompatible_data_model ( "Error: Unable to upgrade MCellReactionProperty data model to current version." )
                return None

            return dm

        def build_properties_from_data_model ( self, context, dm_dict ):
            # Check that the data model version matches the version for this property group
            if dm_dict['data_model_version'] != "DM_2014_10_24_1638":
                data_model.handle_incompatible_data_model ( "Error: Unable to upgrade MCellReactionProperty data model to current version." )
            self.name = dm_dict["name"]
            self.rxn_name = dm_dict["rxn_name"]
            self.reactants = dm_dict["reactants"]
            self.products = dm_dict["products"]
            self.type = dm_dict["rxn_type"]
            self.variable_rate_switch = dm_dict["variable_rate_switch"]
            self.variable_rate = dm_dict["variable_rate"]
            self.variable_rate_valid = dm_dict["variable_rate_valid"]
            self.fwd_rate.set_expr ( dm_dict["fwd_rate"] )
            self.bkwd_rate.set_expr ( dm_dict["bkwd_rate"] )
            # TODO: The following logic doesn't seem right ... we might want to check it!!
            if self.type == 'irreversible':
                # Check if a variable rate constant file is specified
                if self.variable_rate_switch and self.variable_rate_valid:
                    variable_rate_text = bpy.data.texts[self.variable_rate].as_string()
                    self.store_variable_rate_text ( context, self.variable_rate, dm_dict["variable_rate_text"] )

        def check_properties_after_building ( self, context ):
            print ( "check_properties_after_building not implemented for " + str(self) )

As with the earlier example, the "build_data_model_from_properties" function creates a dictionary containing an entry for each CellBlender Property and the "build_properties_from_data_model" function reverses this process. Note that the "build_properties_from_data_model" first checks the version of the data model to be sure that it matches the currently expected values for the current addon.

So the adding or changing CellBlender properties involves changing the Property definitions themselves and then updating the functions that store them in the data model and restore them from ALL previous versions of the data model.

The current CellBlender code contains a number of upgrade examples, and they each provide a useful guide. For simplicity, the following example demonstrates the process for an imaginary scenario.

In this example, there are 5 possible data models that might be found in a .blend file:

1. No data model at all.
2. A data model with no volume representation at all.
3. A data model representing a particular volume quantity as a scalar "volume".
4. A data model representing the previous volume quantity as lengths in x, y, and z.
5. Some other data model that this addon doesn't understand.

So the logic first checks if there is no data model (case 1 above). In that case it just adds a version number identifying a version that had no volume quantity at all - identified in this example as DM_2014_12_20_1651. Now that data model has been "upgraded" to the DM_2014_12_20_1651 version.

The logic then checks for any data models identified with DM_2014_12_20_1651. That version of the data model (case 2 above) needs a volume added, so the default volume is added to the data model and the data model version is changed to DM_2014_12_20_1739. Note that if the original data model had no version, it was FIRST upgraded to have a version and then recognized as needing a volume. The data model has now been upgraded to the DM_2014_12_20_1739 version (has a volume).

Next, the logic checks for a data model version of DM_2014_12_20_1739. That version will have a scalar volume (case 3 above) which will need to be converted into the three lengths for x, y, and z. In this case, the cube root of the volume is used for each of the three lengths. That produces a data model version of DM_2014_12_20_1747 (which happens to be the current version).

Finally, the logic verifies that the data model has, indeed, been upgraded to match the current version - DM_2014_12_20_1747 (case 4 above). If not (case 5 above), then an error is displayed. Otherwise, the entries in the data model are used to copy into the current Blender properties of the addon.

Here's the actual code that does the data model upgrading:

      @staticmethod
      def upgrade_data_model ( dm ):
            # Upgrade the data model as needed. Return updated data model or None if it can't be upgraded.
            if not ('data_model_version' in dm):
                # Must have opened a file prior to this data model / versioning system
                dm['data_model_version'] = "DM_2014_12_20_1651"

            if dm['data_model_version'] == "DM_2014_12_20_1651":
                # Add the volume to the Data Model
                print ( "Adding Volume to the data model" )
                dm['volume'] = 1.0
                dm['data_model_version'] = "DM_2014_12_20_1739"

            if dm['data_model_version'] == "DM_2014_12_20_1739":
                # Change the volume representation to 3 dimensions
                print ( "Change the volume to x, y, z" )
                # We only know the volume, so use cube root of volume for each side:
                l = pow(dm['volume'],1.0/3.0)
                dm['len_x'] = l;
                dm['len_y'] = l;
                dm['len_z'] = l;
                # Get rid of the old volume from the data model (also not in this property group)
                dm.pop('volume')
                dm['data_model_version'] = "DM_2014_12_20_1747"

            # Check that the upgraded data model version matches the version for this property group
            if dm['data_model_version'] != "DM_2014_12_20_1747":
                data_model.flag_incompatible_data_model ( "Error: Unable to upgrade this data model." )
                return None

            return dm

Note that there is no Blender-specific code in the data model upgrading process. The data model only uses basic Python data types and this upgrading can be done without any reference to Blender's data. Also note that the "upgrade_data_model" function is a "staticmethod" which means that it can be called without a specific reference to an object of that type. This supports upgrading of data models without having to create any Blender properties at all.

To complete this example, here's the "build_properties_from_data_model" function for this example:

        def build_properties_from_data_model ( self, context, dm ):
            # Check that the data model version matches the version for this property group
            if dm['data_model_version'] != "DM_2014_12_20_1747":
                data_model.handle_incompatible_data_model ( "Error: Unable to upgrade data model." )
            else:
                # Now convert the updated Data Model into Blender's Properties for the current version
                print ( "Overwriting properites based on data in the data model dictionary" )
                self.lenx = dm['len_x'];
                self.leny = dm['len_y'];
                self.lenz = dm['len_z'];
                self.versions_match = True
                print ( "Done overwriting properites based on data in the data model dictionary" )

Note that the "build_properties_from_data_model" only needs to worry about building properties from the CURRENT data model. If it is passed any other version of the data model it calls an error function to handle that situation.

In review, each class contains 4 data model support functions:

* **build_data_model_from_properties** ( self, context )
     - Build a data model from the current version of Blender's properties.

*  **build_properties_from_data_model** ( self, context, dm_dict )
     - Build Blender's properties from a current version of the data model.

*  **upgrade_data_model** ( dm )
     - Convert an older data model to the version used in this addon.

*  **check_properties_after_building** ( self, context )
     - Perform consistency checks and make linkages after all properties have been built.

At least one of these 4 support functions is called when CellBlender:

* Saves a .blend file
* Loads a .blend file
* Imports a data model
* Exports a data model