# Engines and Runners #

## Introduction ##

CellBlender supports different kinds of simulations run on different kinds of computing platforms. The Engines and Runners API provides a specification for ensuring that each kind of simulator can be run on each computing platform.

## API functions ##

    1st Priority: prepare_runs_no_data_model
    2nd Priority: prepare_runs_data_model_no_geom
    3rd Priority: prepare_runs_data_model_full
