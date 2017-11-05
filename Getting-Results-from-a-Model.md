## Getting Reactions from a Finite Element Model
Call the GetReaction function built into the FEModel class as follows:

    Call myModel.GetReaction("N2", FX)
    Call myModel.GetReaction("N1", FY)
    Call myModel.GetReaction("N1", MZ)

These three lines get the reaction in the X direction at node "N2", the reaction in the Y direction at "N1", and the moment reaction at node "N1". 
