# Producing and publishing the set of vscode built-in extensions

## What are they?

## Producing

## Publishing to openvsx.org

## 3PP IP / Security

### License Check
Eclipse Theia is an Eclipse Foundation project, we follow the Foundation's IP process regarding 3PPs (runtime dependencies as well as "build and test" dependencies, obtained from the public `npm` registry). See the Eclipse Foundation [Project Handbook IP section](https://www.eclipse.org/projects/handbook/#ip) for more details. We use [dash-licenses](https://github.com/eclipse/dash-licenses) to obtain (mostly) automated approval for the 3PP dependencies used to build the built-in extensions. This is done manually ATM, documented in details [here](https://github.com/eclipse-theia/vscode-builtin-extensions/blob/master/README-3PP-LICENSE-CHECK-AND-AUDIT.md#3pp-license-check-builtins)


### Vulnerability Check
At the moment this is only informational. This check's results will uncover vulnerabilities in 3PP dependencies, some versions of which now have security vulnerabilities reported against them, that were not known at the time of the corresponding Visual Studio Code product. The portrait has recently improved a lot, because we have made rapid progress in supporting newer vscode extensions API versions. This means the vscode built-in extensions we produce for the newer APIs are based on more recent code, that have accumulated less vulnerability reports. When we catch-up and stay close to the most recent API, the built-in extensions we build here will have close to zero vulnerabilities, when we produce and publish them.

See [here](https://github.com/eclipse-theia/vscode-builtin-extensions/blob/master/README-3PP-LICENSE-CHECK-AND-AUDIT.md#security-vulnerability-audit-builtins) for how to run `yarn audit`, for the full set of built-in extensions.
