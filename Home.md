

**ded** (**D**igital **E**volutionary **D**ynamics) is a tool that has grown out of my desire to have a system that supports me doing research in evolutionary theory (in digital systems, of course). At a very abstract level, the motivation of ded is the same as MABE, i.e. to make evolutionary research easier. The specifics of the implementation, usage patterns, and structure, are different in many ways though. The general principles behind the design of ded are:

 1. Reusability

Components in many evolutionary experiments are similar, if not identical. It's really nice to not have to expend effort in re-implementing these components over and over again. In cases where the components are basically the same, but vary slightly, the modification to the components should be easy to make.

 2. Composability

Components in experiments can often be expressed as a composition of other components. e.g. if I have an ANN and a MarkovBrain, and I want to create an ANN, where each node is a MarkovBrain, I should be able to simply compose existing components instead of having to implement this "new" component separately.

 3. Experimentability

When I want to run a particular set of simulations, I need to specify the components, the parameters of these components, how these components interact with each other, and I usually want to vary these along some specific parameter. All of this should be easily specifiable using a simple yet flexible scripting language. An important goal is the production of high quality diagnostics when a script specifies an invalid simulation. A script that doesn't generate an error with a diagnostic should generate a valid, and unambiguous simulation.

While this tool is currently intended for my own personal research, there are advantages to such a tool when used by multiple research teams, and a long term goal would be to have this tool be used by more than myself.