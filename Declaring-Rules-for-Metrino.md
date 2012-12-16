With the models, we got from the Modelbus service we can start an analysis. Therefore we want to use Metrino, which expects OCL (Object Constraint Language) as a description of the requests. OCL generally spoken is a declarative language for describing rules which apply on UML-Models.

In OCL there are 7 constraints to distinguish:
1. Invariants have to apply on either an instance or an association.
2. Pre- and postconditions have to apply every time, when the according operation begins or ends.
3. Initial and derived values are the constraints for other derived values.
4. You can define new attributes and operations, that are not defined in the model.
5. If there is a state transition, guards have to apply.

With this set of rules, we can define metrics on the models.

You can find a complete OCL specification [here](http://www.omg.org/spec/OCL/2.2/).