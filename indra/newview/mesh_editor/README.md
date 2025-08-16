# Firestorm Mesh Editor Addon

An in-world mesh creation and editing tool for Second Life, integrated directly into the Firestorm viewer. Create and modify mesh 
objects without leaving SL or using external 3D software.

## Vision

Eliminate the need for external 3D modeling software for common Second Life building tasks. Start with simple architectural 
primitives and evolve into a comprehensive mesh creation toolkit optimized for SL's specific requirements and limitations.

## Core Features (Current Focus)

### Mesh Creation & Editing
- **Primitive-based creation**: Start with parametric boxes, cylinders, spheres with adjustable subdivision
- **Direct vertex, edge, and face manipulation** in the 3D viewport
- **Building-focused operations**:
  - Wall extrusion
  - Window/door boolean cutting
  - Roof generation tools
  - Stair creation utilities
- **Snap-to-grid and alignment tools** for precise architectural builds
- **Convert existing SL prims** to editable mesh

### SL-Specific Optimizations
- **Automatic validation** for common SL mesh issues:
  - Inverted normals detection and fixing
  - Non-manifold edge detection
  - Face count warnings (soft warning approaching 2000 tris, hard stop at limit)
- **Automatic optimization**:
  - Co-planar face merging
  - Duplicate vertex welding
  - Physics shape optimization (convex hull generation)
- **Built-in DAE 1.4 (Collada) export** with SL-specific formatting

### Performance & Architecture
- **Client-side editing** with minimal server communication until upload
- **Reduced viewport rendering mode** during editing (wireframe/solid shading)
- **Placeholder prim display** for other users during edit sessions
- **Memory-efficient data structures** with potential AWS offloading for complex operations (future)

## Technical Architecture

### Integration
- **Direct C++ integration** with Firestorm viewer source
- **Separate floater window** for mesh editing tools
- **OpenGL rendering pipeline integration** for real-time preview
- **Hooks into existing SL mesh upload pipeline**

### Edit Mode Workflow
1. Right-click object 
 "Edit Mesh" (owner-only option)
2. Object enters edit mode:
   - Locally: Full editing interface with wireframe/solid preview
   - Other users: See placeholder prim
3. Edit operations performed client-side
4. On completion: Generate LODs using SL's existing system
5. Preview upload with cost calculation
6. Commit upload through modified mesh uploader

## Roadmap

### Phase 1: Foundation (Current)
- [ ] Basic viewer integration and edit mode framework
- [ ] Primitive mesh generation (box, cylinder, sphere)
- [ ] Vertex/edge/face selection and manipulation
- [ ] Basic transform tools (move, rotate, scale)
- [ ] Undo/redo system (basic)
- [ ] Grid snapping and alignment tools

### Phase 2: Building Tools
- [ ] Wall extrusion tool
- [ ] Boolean operations for doors/windows
- [ ] Roof generation primitives
- [ ] Stair builder tool
- [ ] Co-planar face merging
- [ ] Normal fixing tools

### Phase 3: Optimization & Polish
- [ ] Automatic LOD generation (custom algorithm)
- [ ] Advanced undo/redo with history
- [ ] Parametric input for dimensions
- [ ] Physics shape preview and optimization
- [ ] Material/face assignment tools

### Phase 4: Advanced Features
- [ ] UV mapping tools (basic)
- [ ] GLTF import/export support
- [ ] Server-side collaborative editing (AWS backend)
- [ ] Template library for common building elements
- [ ] Procedural generation tools

### Phase 5: Future Vision
- [ ] Sculpting tools for organic shapes
- [ ] Rigged mesh support
- [ ] Animation timeline
- [ ] Full UV unwrapping and texturing
- [ ] Replace default SL mesh uploader entirely

## Development Setup

### Prerequisites
- Firestorm viewer source code
- Visual Studio 2022 (Windows) / Xcode (macOS) / GCC (Linux)
- CMake 3.16+
- Python 3.x
- Autobuild

### Building
```bash
# Clone Firestorm source
git clone https://github.com/FirestormViewer/phoenix-firestorm.git
cd phoenix-firestorm

# Apply mesh editor patches
git apply mesh-editor-addon.patch

# Configure and build
autobuild configure -c ReleaseFS_open
autobuild build -c ReleaseFS_open
```

### Project Structure
```
mesh-editor/

 src/

   
 mesh_editor_floater.cpp    # Main UI window

   
 mesh_editor_tool.cpp       # Viewport tool handling

   
 mesh_operations.cpp        # Mesh manipulation algorithms

   
 mesh_validator.cpp         # SL-specific validation

   
 mesh_renderer.cpp          # OpenGL rendering

 include/

   
 mesh_editor/

       
 *.h                    # Header files

 resources/
    
 xui/                        # UI XML definitions
```

## Contributing

This is an open-source project aimed at improving the Second Life building experience. Contributions welcome!

### Priority Areas
- OpenGL rendering optimization
- Mesh operation algorithms
- UI/UX improvements
- SL-specific optimizations
- Building tool suggestions

### Guidelines
- Follow Firestorm coding standards
- Test with various complexity meshes (up to 2000 tris)
- Ensure compatibility with SL's mesh upload requirements
- Document any new mesh operations

## Technical Constraints

- **Triangle limit**: 2000 (hard limit for initial release)
- **Vertex precision**: SL's 64m x 64m x 64m bounding box
- **File format**: DAE 1.4 (Collada) for SL compatibility
- **Physics**: Must generate valid convex hull or triangle mesh
- **LODs**: 4 levels required (High, Medium, Low, Lowest)

## Known Limitations

- No rigged mesh support (initial release)
- UV mapping requires external tools (for now)
- Single-user editing only (no collaborative editing yet)
- Limited to static meshes

## License

Licensed under the LGPL v2.1, consistent with Firestorm Viewer licensing.

## Support

- **Discord**: [Firestorm Development Channel]
- **JIRA**: Report issues with [MESH-EDITOR] tag
- **Wiki**: https://wiki.firestormviewer.org/mesh_editor

## Acknowledgments

Built on top of the excellent Firestorm Viewer project. Special thanks to the Firestorm team and the Second Life open-source 
community.

---

*Making mesh creation accessible to every Second Life builder.*
