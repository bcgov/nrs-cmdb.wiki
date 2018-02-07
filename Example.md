Components:
- Node: 
- Artifact:
- ArtifactVersion:
- Component:
- Environment:
- ComponentEnvironment:
- System:
- DeploymentSpec:
- ArtifactDeploymentSpec:

Rules:
* ArtifactVersion is a manifestation of an Artifact
* ArtifactVersion are deployed to Nodes and the deployment manifests Components
* Components are manifestation of Artifacts
* ComponentEnvironment is the manifested instance of a component in a specific Environment
* Environment is a grouping of ComponentEnvironment


How to handle Environment and Version parameters?