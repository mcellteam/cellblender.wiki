## Overview of the CellBlender Test Suite:

The CellBlender Test Suite consists of a somewhat simple add-on designed to help developers quickly run through a series of CellBlender tests. As of this writing, the test suite contains 22 tests and it takes less than 2 minutes to run through all of them.

The test suite works by invoking the various Blender/CellBlender operators and setting various Blender/CellBlender properties. Eventually, each test generates an MDL file which is checked against a "known good" MDL file for that test. If they match exactly (comparison of SHA1 hash), then the test passes and a green check mark appears with the word "Pass". If they don't match exactly, Blender exits immediately ... _so there is little chance of not noticing a failure!!_

The test suite starts each test by completely reinitializing the CellBlender add-on and then invoking the operators and setting the properties needed for the test. That means that CellBlender should NOT typically be enabled when running the test suite. The test suite will do that automatically for each test.

Resetting after each test is done by reloading the startup file. In other words, the startup file should contain the desired **pre-test** configuration of Blender. That will be the configuration of windows, panels, etc that you want to have for the start of each test. All objects in the scene will be deleted by each test anyway, so it's suggested that all objects (cube, camera, lamp...) be removed before saving the startup file to eliminate any confusion. The CellBlender Test Suite panel has convenient buttons for "Load Startup" and "Save Startup" to make this easier.

The primary goal of the CellBlender Test Suite is to make quick checks of CellBlender ... not MCell. The focus is on ensuring that a known sequence of CellBlender operations will produce the proper set of MDL files. For that reason, it is typically not necessary to run MCell to verify the passing of each test. However, it's sometimes helpful to run MCell anyway to observe the results. For that purpose, the CellBlender Test Suite contains a "Run MCell" check box. If that box is checked, then MCell will be launched for each test, and the test suite will wait for the MCell run to complete (Note: at this time the test suite waits a fixed amount of time for MCell to complete since it doesn't contain code to check for completion). If a series of tests are to be run, it's a good idea to set the status of the "Run MCell" box to the desired value and save it in the startup file so it will be set properly after the "Load Startup" done before each test.

## Running a series of Tests:

Start by preparing to run the CellBlender Test Suite as described below (that's the hardest part). Then open the panel for the tests that you want to run ("Simple Geometry Tests" for example). Since you'll be reloading the startup file after each test, and since you don't want to have to reopen the test panel each time, simply save the startup file with the panel open. Then when you reload the startup file, it will still be open. The same is true with the "Run MCell" check box - set it and then click the "Save Startup" button.

Once all that is done, the testing is very easy. Just click each test and wait for the result (question mark turns to a green check mark ... or Blender exits). After each test has passed, click the "Load Startup" button and then run another test. When you've run all the tests in one group, click "Load Startup" one more time, close the panel you've been testing, open another testing panel, and save the startup file again. Then repeat the process of "Load Startup", run a test, observe results, "Load Startup", run a test, observe results, ...

## Preparing and Running the Test Suite:

This is a step by step recipe for setting up CellBlender for running a series of tests. Each step contains a series of actions that should be done for that step. Menu/submenu commands are separated by a forward slash, and actions are separated by a comma.

1. Create a directory (folder) for your testing files and start Blender from that location.

2. Start with a fresh startup file ( File/Load Factory Settings, File/Save Startup File, File/User Preferences/Save User Settings, close )

3. Enable the CellBlender Test Suite: ( File/User Preferences, Add-ons, Cell Modeling, CellBlender Test Suite, Save User Settings, close )

4. Properties Panel, Scene tab, collapse all sub-panels except "CellBlender Test Suite"

5. Set Path To MCell Binary, collapse "Setup Panel", click "Save Startup" button

6. Configure windows and other features/panels as desired for testing, click "Save Startup" button again.

7. Open a testing group and click the "Save Startup" button

8. Click each test and wait for the result (question mark turns to a green check mark ... or Blender exits). After each test has passed, click the "Load Startup" button and then run another test. When you've run all the tests in one group, click "Load Startup" one more time, close the panel you've been testing, open another testing panel, and save the startup file again. Then repeat the process of "Load Startup", run a test, observe results, "Load Startup", run a test, observe results, "Load Startup", run a test, observe results, ...

## Other Uses for the CellBlender Test Suite:

In addition to running a series of tests, the CellBlender Test Suite can be used for demonstrations and to generate starting models for additional experimentation. For example, the E.coli MinD/MinE system is available as one of the test cases. To use that model as a "baseline", simply run that case (following the steps listed above) with the "Run MCell" button disabled. That will build the entire model and it will be ready to run. Just save the blend file in the location of your choice, and open the normal CellBlender tab to make changes or run.

The CellBlender Test Suite contains many specialized tests designed to test specific items. But it also contains Complete Model Tests including the Lotka Volterra model, the Organelle model, and the E.coli MinD/MinE system. These complete models may serve as starting points for building additional models.

## Source Code:

The entire CellBlender Test Suite is currently contained in the single file: "test_suite/cellblender_test_suite.py". This file contains two kinds of code:

1. Testing Infrastructure
2. Actual Test Cases

The purpose of the infrastructure code is to make the individual test cases as clear and easy to write as possible. The infrastructure code is mostly contained in the "CellBlender_Model" class, and each test will typically start by creating a "cb_model" object of type "CellBlender_Model". The cb_model is then customized by adding molecule species, adding release sites, adding reactions, adding model objects, etc. Eventually, the "run_model" method is called which will generate the MDL for the model and run MCell (if the RunMCell button is checked). After the run, the "compare_mdl_with_sha1" will check the results and provide the green check mark (if they match) or exit Blender (if they don't match). Also after the run, a few other operations may be performed (like changing the view distance and playing the animation). Currently, because molecules don't exist until after the run, all molecule display changes must be made after the run and there are some unresolved problems in that process.

The following code shows a typical test case:

`###########################################################################################################
group_name = "Simple Geometry Tests"
test_name = "Cube Surface Test"
operator_name = "cellblender_test.cube_surf_test"
next_test_group_num = register_test ( test_groups, group_name, test_name, operator_name, next_test_group_num )

class CubeSurfaceTestOp(bpy.types.Operator):
    bl_idname = operator_name
    bl_label = test_name

    def invoke(self, context, event):
        self.execute ( context )
        return {'FINISHED'}

    def execute(self, context):

        cb_model = CellBlender_Model ( context )

        scn = cb_model.get_scene()
        mcell = cb_model.get_mcell()

        cb_model.add_cube_to_model ( name="Cell", draw_type="WIRE" )
        cb_model.add_surface_region_to_model_by_normal ( "Cell", "top", 0, 0, 1, 0.8 )

        mola = cb_model.add_molecule_species_to_model ( name="a", diff_const_expr="1e-6" )
        mols = cb_model.add_molecule_species_to_model ( name="s", mol_type="2D", diff_const_expr="1e-6" )
        molb = cb_model.add_molecule_species_to_model ( name="b", diff_const_expr="1e-6" )

        cb_model.add_molecule_release_site_to_model ( mol="a", shape="OBJECT", obj_expr="Cell", q_expr="1000" )
        cb_model.add_molecule_release_site_to_model ( mol="s", shape="OBJECT", obj_expr="Cell[top]", orient="'", q_expr="1000" )
        #### Add a single b molecule so the display values can be set ... otherwise they're not applied properly
        cb_model.add_molecule_release_site_to_model ( mol="b", q_expr="1", shape="SPHERICAL", d="0", z="1.001" )


        cb_model.add_reaction_to_model ( rin="a' + s,", rtype="irreversible", rout="b, + s,", fwd_rate="1e8", bkwd_rate="" )


        cb_model.run_model ( iterations='500', time_step='1e-6', wait_time=6.0 )

        cb_model.compare_mdl_with_sha1 ( "32312790f206beaa798ce0a7218f1f712840b0d5", test_name="Cube Surface Test" )

        cb_model.refresh_molecules()
        
        scn.frame_current = 1

        cb_model.change_molecule_display ( mola, glyph='Cube', scale=3.0, red=1.0, green=0.0, blue=0.0 )
        cb_model.change_molecule_display ( mols, glyph='Cone', scale=3.0, red=0.0, green=1.0, blue=0.0 )
        cb_model.change_molecule_display ( molb, glyph='Cube', scale=6.0, red=1.0, green=1.0, blue=1.0 )

        cb_model.set_view_back()

        cb_model.scale_view_distance ( 0.25 )

        cb_model.play_animation()

        return { 'FINISHED' }



###########################################################################################################
`
