# VoxelChunk

### How does it work

On initialising a `BlockType[,,] VoxelIndex` gets generated that contains the type of every block in a chunk, even the empty ones (BLOCK_AIR). 

When `NeedsUpdate` is set the Coroutine gets started that syncs the actual voxel grid to the `VoxelIndex`, creating and destroying changed voxels. Afterwards the `MeshCombiner` picks up all active chunks and combines them to the final mesh, updates the `MeshCollider` and populates all that. 