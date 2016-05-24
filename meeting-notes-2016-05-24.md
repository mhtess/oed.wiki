# cleanups

type signature of models: explore making models just samplers for p(y | x)

for examples, write the choice for ignorance versus predictive prior inside the model files rather than having it in oed.wppl and selectively commenting stuff out to do ignorance prior.

unify data (+ better names), unify plotting code in nips repo

anonymize experimental data and include in git

document how to produce all the data for the nips paper

document webppl dependencies (i believe this should just work with most recent commits to dev branch [my fix to remove binomial scoring approx])

# future plans

what do we need to do to make this usable for the lab?
- case study in mixed effects models. possibly a good intern project?
- case study in scaling up inference to large combinatoric experiment spaces
- case study in parameter estimation for a single model (make sure that supports for model posterior and prior are the same so that kl works out)
- does OED correctly raise a red flag in cases where models are not identifiable?
- relation to bayesian staircase?
- we would like to have some measure of uncertainty in expected information gain that we can assess actual information gain from. the variance of expected information gain is too small to be useful for this purpose... can we come up with a better uncertainty measure?

possible real case studies for interns this summer:
- nested model comparison (relation to savage-dickey?)
- uncertainty measure for eig
- wonky rsa versus rsa
- polite rsa versus rsa
- iterated experimentation (e.g., prior elicitation)

let's start by giving them easier half-projects (e.g., polite rsa versus rsa)