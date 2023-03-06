Welcome to the In-Cognitive wiki!

# EXECUTION & STRUCTURE:
To run the application, the user needs only to locally download the repository and execute the main.py module.
The In-Cognitive GUI provides all necessary interaction between the end-user and back-end code.
The communication between the back-end code and GUI is deployed via the core Python dictionary, the `fcm_layout_dict`. 

![Screenshot 2023-03-06 at 11 29 28](https://user-images.githubusercontent.com/88409436/223070627-046c6e05-31a8-42a9-93bc-85670a5ff6a9.png)
**Figure 1.** In-Cognitive application architecture
***

# STEP-BY-STEP INSTRUCTIONS

## FCM layout creation:
The user can modify the tables in the _Inputs_ panel or upload, on the upper right-hand side of the GUI, a predefined Excel file (see [example excel file format](https://github.com/ThemisKoutsellis/InCognitive/blob/master/fcm-topology-input-file-example.xlsx)). The excel file allows the user to insert the nodes along with their initial values, interconnections, weights, auto-correlation lags, and whether they are input or output nodes. There are also some options for _auto-weights_ and _auto-lag_.

Once, the user modifies the tables or uploads an input excel file, the `fcm_layout_dict` is updated, automatically. Afterwards, the application provides a visual depiction of the input FCM layout in a circular layout (upper left-hand side of GUI, _FCM illustration_ panel).

## Configuration of simulation parameters: 
Ιn the _MCFCM simulation parameters_ panel (lower left-hand side of GUI) users can choose if the input node values or/and the weights are considered random variables, adding a parameter of uncertainty. If so, users can specify the standard deviation and also choose if zero weights will also be considered random variables by ticking the _variance of zero weights_ box. Next, the user can choose the parameter λ and the transfer function. Lastly, the FCM simulation is run by clicking the "Execute simulation" button.

## Simulation
Τhe application is set in such a way that all values fall within the "almost-linear" region of the transfer function. If users choose to manually insert the value of parameter λ, the application provides a warning in case the parameter λ yields node values outside the "almost-linear" region.
The back-end code, could run in two modes: i. naive FCM simulation and ii. Monte Carlo FCM (MCFCM) simulation. The latter is automatically activated if users select the _Input nodes variation_ or/and _weights variation_ box(es). Otherwise the _naive FCM simulation_ mode is activated.
 
 
### i. Naive FCM simulation
This simulation mode is activated when weights and input node values are constants. The iterative FCM formula is executed until 
the convergence for all nodes.

### ii. Monte Carlo FCM (MCFCM) simulation:
If users choose to have variable input node values and/or weights, the application runs a MCFCM mode, employing the Beta distribution; the procedure of _Naive FCM simulation_ mode is executed N times. For each iteration the input node values and/or the weights are sampled by the Beta distribution. The parameter _N_ and the standard deviation of the Beta distribution are specified by the users via the corresponding selecting-boxes of _MCFCM simulation parameters_ panel.

## Results:
After the simulation is completed (with or without an MC procedure), the application informs the user and depicts the results in the "Results" panel.
In the plots generated, the x-axis corresponds to node values and the y-axis to node names. The results of the naive FCM mode are demonstrated with red dots. If the user had chosen the MCFCM mode, the plots also demonstrate the distribution of each node with a light blue colour on top of the red dots.

![Screenshot 2023-03-06 at 13 04 27](https://user-images.githubusercontent.com/88409436/223093193-f0a0f78e-3d88-4388-9ecc-61032abe88f6.png)

**Figure 2.** Illustrative example of _Results_ panel



