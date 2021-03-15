# On Visual Studio Marketplace:
- Install `vsce` via npm
- `vsce publish x.y.z` in the git folder sets version, builds and publishes. Token needed.

# On Open VSX:
- Install `ovsx` via npm
- `npx ovsx publish -p <token>` (doing after 'Visual Studio Marketplace' incremented the version)