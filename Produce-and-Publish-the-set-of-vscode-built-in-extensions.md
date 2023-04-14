
## The "builtins" - What are they?

## Producing

## Publishing to openvsx.org

## 3PP IP / Security

### 3PP License Check
Eclipse Theia is an Eclipse Foundation project, we follow the Foundation's IP process regarding 3PPs (runtime dependencies as well as "build and test" dependencies, obtained from the public `npm` registry). See the Eclipse Foundation [Project Handbook IP section](https://www.eclipse.org/projects/handbook/#ip) for more details. We use [dash-licenses](https://github.com/eclipse/dash-licenses) to obtain (mostly) automated approval for the 3PP dependencies used to build the built-in extensions. This is done manually ATM, documented in details [here](https://github.com/eclipse-theia/vscode-builtin-extensions/blob/master/README-3PP-LICENSE-CHECK-AND-AUDIT.md#3pp-license-check-builtins)


### 3PP Vulnerability Audit
At the moment this is only informational. This check uncovers known vulnerabilities in 3PP dependencies, in specific versions of dependencies, used by the current set of builtins. There used to be a lot when we were a couple of years late in producing a set of older built-ins. The portrait has recently improved a lot, because we have made rapid progress in supporting newer vscode extensions API versions. This means the vscode built-in extensions we produced recently are based on more recent packages, that have accumulated less vulnerability reports. When we catch-up and stay on top of new APIs as they are released, the built-in extensions we build will have close to zero vulnerabilities, in the moment when we produce and publish them, just like their twins that are part of the most recently released version of Visual Studio Code product.

See [here](https://github.com/eclipse-theia/vscode-builtin-extensions/blob/master/README-3PP-LICENSE-CHECK-AND-AUDIT.md#security-vulnerability-audit-builtins) for how to run `yarn audit`, for the full set of built-in extensions.
