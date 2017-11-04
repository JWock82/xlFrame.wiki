## What You Need to Know to Use xlFrame
An advanced knowledge of Visual Basic for Applications (VBA) is not required to get going with xlFrame; however, you will need to know a few of the basics such as:

* Using variables
* Using functions and subroutines
* Reading from and writing to cells in an Excel workbook using the "Range" object
* Organization of VBA projects (modules)
* Instantiating and using existing classes - Creating classes of your own is not necessary
* Using Microsoft's Intellisense to guide you

These are not difficult concepts to learn, and online examples are abundant. You can probably pick these things up with about 5-10 hours of your time invested. If you are new to VBA, I recommend using the following website to come up to speed: <http://www.excel-easy.com/vba.html>

## Importing the Files
Download and save the files in the "Modules" and "Class Modules" folders. From Microsoft Excel, access the VBA integrated development environment (IDE). You can get there quickly by pressing Alt+F11 within Excel. From the IDE's menu, select "File->Import File..." and browse to location where you saved the files. You'll have to import each of the modules and class modules one at a time.

## Creating a New Finite Element Model
The FEModel class is used to generate a finite element model. To create a new model simply use a statement like this:

    Dim myFrame As New FEModel

That's all there is to it. You now have a new finite element model named "myFrame". The name is arbitrary. You can use any name you like.

## Adding Nodes to the Finite Element Model
The AddNode function is built into the FEModel class to add nodes to the model. Access it using the dot operator "." as follows:

    myFrame.AddNode("N1", 0, 0)
    myFrame.AddNode("N2", 5, 10)

This example added two nodes named "N1" and "N2" to the model "myFrame". Again, the names "N1" and "N2" are arbitrary. You can use any name you like. The coordinates of "N1" are X = 0 and Y = 0. The coordinates of "N2" are X = 5, and Y = 10.

## Adding Members to the Finite Element Model
Members can be added using the AddMember function of the FEModel class.

    myFrame.AddMember("M1", "N1", "N2", 29000, 100, 15)

This example just created a member named "M1" spanning from node "N1" to node "N2", with a modulus of elasticity of 29000, a moment of inertia of 100, and an area of 15. Note that if "N1" and "N2" were not previously added to the model, this would produce an error.

xlFrame can use any unit system, as long as they are all consistent with each other (i.e. don't mix inches and feet in one model - use one or the other).

## Adding Supports to the Finite Element Model
Supports can be added as follows:

    myFrame.EditSupport("N1", True, True, False)
    myFrame.EditSupport("N2", False, True, True)

This added a support to node "N1" in the X and Y directions, The rotation about the Z axis has been left free. For node "N2" a support has been added in the Y direction, and rotation about the Z axis has been restrained.

## Editing Member End Releases
End releases can be used to model hinges at each end of a member:

    myFrame.EditEndReleases("M1", True, False)

This code added an end release to the start of the member, and left the end of the member fixed.

## Adding Nodal Loads to the Finite Element Model
Nodal loads can be added as follows:

    myFrame.AddNodeLoad("N1", 5, 3 -30)

This added a nodal load to node "N1". The load is 5 in the X direction, 3 in the Y direction and a moment of -30 has been applied.

## Adding Member Loads to the Finite Element Model
