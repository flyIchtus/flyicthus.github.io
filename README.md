## Research ideas

This site will document personal research ideas and organisation. 

# Main current research themes

- neural networks for numerical weather prediction (AI-NWP) at regional scale
- evaluation of weather forecasts (ensemble and deterministic)

# Missing pieces

- bring more physics into evaluation
- bring more physics into the networks themselves

# Questions of interest

 - representing physics in AI-NWP models
 - the specific challenges for high-resolution, regional scale : convection, boundary layer, fog, hail, etc..

Main topic as prospective : **helping neural networks to represent convection at regional scale**

## Topic and axes

The rapid development of AI models dedicated to Numerical Weather Prediction has benefitted from extremely fast inferences and good average scores. However, the largest pieces of research have mainly focussed on global, medium-range forecasting tasks. Several National Weather Services, in charge of regional prediction, have since tackled the challenge of developing regional models with a kilometric resolution. ....


# Intro: Representing physics, an elusive notion
    a. Global consistency \
        The predicted fields possess an internal physical consistency that can be assesed through well-known, physics-based diagnostic tools. \
    b. Local consistency \
        The prediction models (NN in our case) can vary their outputs consistently with the variation of their inputs, at least in the small-displacement limit. I.e, tangent linear and adjoint models behave in a physically consistent manner. This *might* be checked with data assimilation balances. For high-resolution modelling, and especially for convection, such balances might be hard to find. \
    c. Interpretability \
        [//] # (TODO: develop this part and search references)
        The neural networks very often incorporate heuristic biases related to the structure of the problem they try to learn. In particular, AI-NWP models very often embed geometrical representations of the fields, whether it's through tokenizing chunks of the sphere (transformer-based), computing coefficients on kernel decompositions (Fourier and Spherical Harmonics Neural Operators) or connected meshes over the computing domains (graph-base networks). The interpretability task is to inspect internal activations of the neural networks to check that they map consistenly (in terms of geometry) to the predicted fields. \

# 1. Diagnostic convection-scale consistency
    a. Event-driven evaluation \
        Build a catalogue of single events \
        Dedicated expertise from forecasters \
    b. Field-driven evaluation \
        Quantitative evaluation of the accuracy for key fields associated with convection. \
        Not only perceptible weather but also important variables such as vertical velocities, shear, cape, precipitable water \
    c. Convection climatology \
        Seasonal and Diurnal cycles, geographical location, driving synoptic patterns (collocation) \
    d. Component-based evaluation \
        Identify a catalog of key components known to be crucial to representing convection (cold pools, density current, low-level jets, presence of a mesocyclone) \
        Track these components across a variety of events and compare their key attributes ( following the structure, amplitude, localisation ideas) between observations, analysis, models. \

# 2. Bringing more physical heuristics into neural networks \
    a. Choices of architecture \
        Bringing height as a dimension into graph neural networks \
    b. Predictands, predictors and loss functions \
        Choosing the right prognostics/diagnostics \
        Enhance the set of variables with relevant parameters (eg clouds, boundary layer) \
        Constrain the networks the right way. \
    c. Formulation of problems \
        Reformulate regression into classification where needed \

# 3. Look for interpretability keys \
    a. Spatio-temporal consistency of prediction with network activations \

    b. Study the approximation dynamics throughout layers \



