The Data Model is supported hierarchically throughout the CellBlender code using our object-oriented design.

So the "top level" MCell object knows how to store and retrieve its own properties, and it then delegates those tasks to the subcomponents of the MCell object (molecule lists, reaction lists, etc). Those subcomponents (often lists) know how to store and retrieve their own properties and further delegate the storage/retrieval of their subcomponents to those subcomponents (individual molecules, individual reactions, etc). And those components might further delegate these tasks to their own subcomponents. The decision about the delegation can be made by the designer of each component. So if the molecule component contains a list of subcomponents, those subcomponents could be stored and retrieved either directly by the molecule component or delegated. Delegation is encouraged, but the decision is up to the designer of each component.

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
        }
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

