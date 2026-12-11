# A3 – parametric and FEA

## Objective

In this assignment I was tasked with designing an aluminum bar for stiffness under direct axial load, whilst limiting the deflection to 0.009 inches. To evaluate the maximum deflection I used the highest load of 500 lbf and the lowest Young's modulus of 8.5 × 10⁶ psi. I calculated the minimum geometry, built a parametric CAD model, and verified the results using Finite Element Analysis (FEA).

## Analyze & Decide

Firstly, I listed the known values provided from the assignment, the density for standard 6061 aluminum(acquired from the default data in solid works), and the diameter of the bar(manually selected).

<img src="A3Knowns.png" alt="Known Values" width="500">

Secondly, I listed the unknown values that I needed to solve for. These included the cross sectional area, length, volume, weight, axial stress, and safety factor. As is standard I also drew an accompanying free body diagram.

<img src="A3Unknowns.png" alt="Unknown Values" width="500">
<img src="A3FBD.png" alt="Free Body Diagram" width="500">

Thirdly I consulted course materials and the internet for the necessary equations for each unknown value.

<img src="A3symbolic.png" alt="Symbolic Solutions" width="500">

Lastly, I manually calculated each unknown value by plugging in respective values from the known values listed and from prior calculations as I went through them.

<img src="A3Numerical.png" alt="Numerical Solutions" width="500">

Once i had all of my manual calculations done, I could then parametrically model the bar in SolidWorks and conduct an FEA on it, validating the design.

Here I input the variables needed in the equations window.

<img src="A3Parametric.png" alt="Parametric Modeling" width="500">

<a href="A3Bar.SLDPRT" download>Download Bar CAD File</a>

Here I applied the fixture and load to the bar as described in the assignment.

<img src="A3FEAsetup.png" alt="Setting Up FEA" width="500">

Here are the Von Mises, Deflection, and Strain result from my FEA. 

<img src="A3VonMises.png" alt="FEA Von Mises" width="500">

<img src="A3Displacement.png" alt="FEA Displacement" width="500">

<img src="A3Strain.png" alt="FEA Strain" width="500">

## Communicate

Design Reflection

The maximum stress found was 2757 psi, which is somewhat larger than my calculated value of 2546 psi, but still results in a valid assessment as it's far less than Sy at 40,000 psi. The maximum displacement is within the parameter of 0.009 in as expected which is to be expected as it is a limiting factor in the parametric math, and the percent difference is essentially 0% but not literally because of minor variations in the simulation modeling. The strain diagram was not really needed for this assignment. I'd trust both deflection measurements the same amount since they are essentially equal.

Pin Hole

Assuming there is a hypothetical 1/8 in pin hole on the left side of the bar, the kt value would be close to 2-2.2, resulting in a max stress at the hole of about 6066 psi which is still far lower than 40,000 psi and results in a valid design.

Lessons Learned

This assignment has taught me more about parametric modeling and how meshes effect FEA results. It also helped me familiarize myself with the solid works program. This assignment showed me how the diameter of a bar greatly effects the length of a bar when controlled for deflection.
