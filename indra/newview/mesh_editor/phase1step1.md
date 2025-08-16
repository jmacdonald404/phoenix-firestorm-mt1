
# Phase 1, Step 1: Basic Viewer Integration & Edit Mode Framework

## Objective
Establish the foundational infrastructure for mesh editing within Firestorm viewer, including the ability to enter/exit edit mode, 
basic UI framework, and rendering pipeline hooks.

## Success Criteria
- [ ] Can right-click an object and see "Edit Mesh" option (owner-only)
- [ ] Entering edit mode switches object to wireframe/solid rendering
- [ ] Other users see a placeholder prim when object is in edit mode
- [ ] Can exit edit mode and restore original object
- [ ] Basic floater window appears with placeholder UI
- [ ] No crashes or memory leaks during mode transitions

## Technical Components

### 1. Core Classes to Create

#### A. `LLMeshEditorMgr` (Singleton Manager)
**Location**: `indra/newview/llmesheditormgr.h/cpp`
```cpp
class LLMeshEditorMgr : public LLSingleton<LLMeshEditorMgr>
{
public:
    // Lifecycle
    void initSingleton();
    void cleanupSingleton();
    
    // Edit mode management
    bool enterEditMode(LLViewerObject* object);
    void exitEditMode(bool save_changes = false);
    bool isInEditMode() const { return mEditingObject != nullptr; }
    
    // Object queries
    LLViewerObject* getEditingObject() { return mEditingObject; }
    bool canEditObject(LLViewerObject* object);
    
private:
    LLViewerObject* mEditingObject;
    LLPointer<LLMeshEditSession> mCurrentSession;
    std::vector<LLVector3> mOriginalVertices;
    LLUUID mPlaceholderPrimID;
};
```

#### B. `LLMeshEditSession` (Edit Session Data)
**Location**: `indra/newview/llmesheditsession.h/cpp`
```cpp
class LLMeshEditSession : public LLRefCount
{
public:
    LLMeshEditSession(LLViewerObject* object);
    ~LLMeshEditSession();
    
    // Mesh data access
    const std::vector<LLVector3>& getVertices() const;
    const std::vector<U16>& getIndices() const;
    
    // Modification tracking
    void markModified() { mModified = true; }
    bool isModified() const { return mModified; }
    
    // Conversion utilities
    bool extractMeshFromObject();
    bool applyMeshToObject();
    
private:
    LLUUID mObjectID;
    std::vector<LLVector3> mVertices;
    std::vector<U16> mIndices;
    std::vector<LLVector3> mNormals;
    bool mModified;
};
```

#### C. `LLFloaterMeshEditor` (UI Window)
**Location**: `indra/newview/llfloatermesheditor.h/cpp`
```cpp
class LLFloaterMeshEditor : public LLFloater
{
public:
    LLFloaterMeshEditor(const LLSD& key);
    virtual ~LLFloaterMeshEditor();
    
    // LLFloater overrides
    virtual BOOL postBuild();
    virtual void onOpen(const LLSD& key);
    virtual void onClose(bool app_quitting);
    
    // UI callbacks
    void onClickExitEdit();
    void onClickSaveEdit();
    void onClickCancelEdit();
    
    // Status updates
    void updateStatus(const std::string& status);
    void updateVertexCount(U32 count);
    void updateTriangleCount(U32 count);
    
private:
    LLTextBox* mStatusText;
    LLTextBox* mVertexCountText;
    LLTextBox* mTriangleCountText;
};
```

### 2. Modifications to Existing Files

#### A. `llviewermenu.cpp` - Add Context Menu Item
```cpp
// In enable_object_edit_mesh()
bool enable_object_edit_mesh()
{
    LLViewerObject* object = LLSelectMgr::getInstance()->getSelection()->getPrimaryObject();
    return LLMeshEditorMgr::getInstance()->canEditObject(object);
}

// In handle_object_edit_mesh()
void handle_object_edit_mesh()
{
    LLViewerObject* object = LLSelectMgr::getInstance()->getSelection()->getPrimaryObject();
    if (object)
    {
        LLMeshEditorMgr::getInstance()->enterEditMode(object);
    }
}

// Register in initialize_menus()
registrar.add("Object.EditMesh", boost::bind(&handle_object_edit_mesh));
enable.add("Object.EnableEditMesh", boost::bind(&enable_object_edit_mesh));
```

#### B. `skins/default/xui/en/menu_object.xml` - Add Menu Entry
```xml
<menu_item_call
    label="Edit Mesh"
    name="Edit Mesh">
    <menu_item_call.on_click
        function="Object.EditMesh" />
    <menu_item_call.on_enable
        function="Object.EnableEditMesh" />
</menu_item_call>
```

#### C. `llviewerobject.cpp` - Add Edit Mode Rendering
```cpp
// Add member variable
bool mInMeshEditMode = false;

// In renderForSelect() or similar
if (mInMeshEditMode)
{
    // Render wireframe/solid instead of textured
    renderMeshEditMode();
    return;
}
```

### 3. Network Protocol Addition

#### A. Message Template Addition (`message_template.msg`)
```
// MeshEditStatus - Notify others about edit mode
{
    MeshEditStatus Low 11234 Trusted Unencoded
    {
        AgentData Single
        {   AgentID         LLUUID }
        {   SessionID       LLUUID }
    }
    {
        ObjectData Single
        {   ObjectID        LLUUID }
        {   IsEditing       BOOL   }
        {   PlaceholderID   LLUUID }
    }
}
```

### 4. Floater UI XML

#### `skins/default/xui/en/floater_mesh_editor.xml`
```xml
<?xml version="1.0" encoding="utf-8" standalone="yes" ?>
<floater
    name="mesh_editor"
    title="Mesh Editor"
    width="350"
    height="500"
    can_resize="true"
    can_minimize="true">
    
    <text
        name="status_text"
        top="10"
        left="10"
        width="330"
        height="20"
        follows="left|top"
        value="Edit Mode Active" />
    
    <panel
        name="info_panel"
        top="40"
        left="10"
        width="330"
        height="60"
        border="true">
        
        <text
            name="vertex_count_label"
            top="10"
            left="10"
            value="Vertices:" />
        <text
            name="vertex_count"
            top="10"
            left="70"
            value="0" />
            
        <text
            name="triangle_count_label"
            top="30"
            left="10"
            value="Triangles:" />
        <text
            name="triangle_count"
            top="30"
            left="70"
            value="0" />
    </panel>
    
    <panel
        name="tools_panel"
        top="110"
        left="10"
        width="330"
        height="300"
        border="true">
        <text
            top="10"
            left="10"
            value="Tools (Phase 1, Step 2+)" />
    </panel>
    
    <button
        name="save_btn"
        label="Save Changes"
        bottom="-40"
        left="10"
        width="100"
        height="25"
        follows="left|bottom" />
        
    <button
        name="cancel_btn"
        label="Cancel"
        bottom="-40"
        left="120"
        width="100"
        height="25"
        follows="left|bottom" />
        
    <button
        name="exit_btn"
        label="Exit Edit Mode"
        bottom="-40"
        right="-10"
        width="100"
        height="25"
        follows="right|bottom" />
</floater>
```

## Implementation Sequence

### Week 1: Core Infrastructure
1. **Day 1-2**: Create `LLMeshEditorMgr` singleton
   - Implement basic lifecycle (init/cleanup)
   - Add object validation (`canEditObject`)
   - Stub out enter/exit methods

2. **Day 3-4**: Create `LLMeshEditSession` class
   - Implement mesh data extraction from `LLVOVolume`
   - Set up vertex/index storage structures
   - Add conversion utilities (prim to mesh data)

3. **Day 5**: Hook into context menu
   - Add menu item to `menu_object.xml`
   - Register handlers in `llviewermenu.cpp`
   - Test right-click 
 "Edit Mesh" appears

### Week 2: Edit Mode & Rendering
4. **Day 6-7**: Implement edit mode entry
   - Create placeholder prim for other users
   - Switch object to local-only rendering
   - Extract mesh data into session

5. **Day 8-9**: Implement rendering switch
   - Add wireframe rendering path
   - Bypass texture pipeline in edit mode
   - Ensure proper GL state management

6. **Day 10**: Implement edit mode exit
   - Restore original object
   - Clean up placeholder prim
   - Handle unsaved changes dialog

### Week 3: UI & Polish
7. **Day 11-12**: Create floater UI
   - Implement `LLFloaterMeshEditor`
   - Wire up basic buttons
   - Display vertex/triangle counts

8. **Day 13-14**: Testing & debugging
   - Memory leak testing
   - Multiple object types (sculpts, mesh, prims)
   - Network testing (placeholder visible to others)

9. **Day 15**: Documentation & cleanup
   - Code comments
   - Basic user documentation
   - Prepare for Step 2

## Testing Checklist

### Functional Tests
- [ ] Right-click menu shows "Edit Mesh" for owned objects only
- [ ] Entering edit mode opens floater window
- [ ] Object switches to wireframe rendering locally
- [ ] Other users see placeholder prim
- [ ] Exit button restores original object
- [ ] Cancel discards changes properly
- [ ] Save changes (stubbed for now)

### Edge Cases
- [ ] Non-mesh objects (regular prims)
- [ ] Sculpted prims
- [ ] Linked sets (edit root prim only for now)
- [ ] Objects with scripts
- [ ] Physical objects
- [ ] Flexi prims (should be disabled)
- [ ] Attachments (should be disabled)

### Performance Tests
- [ ] Memory usage before/during/after edit
- [ ] FPS impact of wireframe rendering
- [ ] Network traffic for placeholder updates
- [ ] Large mesh (approaching 2000 tris)

## Dependencies & Risks

### Dependencies
- Firestorm viewer source (v6.6.x or later)
- Understanding of `LLVOVolume` mesh representation
- OpenGL rendering pipeline knowledge

### Risks & Mitigations
1. **Risk**: Mesh data extraction complexity
   - **Mitigation**: Start with simple prims, add mesh support later

2. **Risk**: Rendering pipeline conflicts
   - **Mitigation**: Use separate render pass, minimal GL state changes

3. **Risk**: Network protocol changes needed
   - **Mitigation**: Use existing prim update messages initially

4. **Risk**: Memory management issues
   - **Mitigation**: Use smart pointers, clear ownership model

## Success Metrics
- Clean compile with no new warnings
- No crashes in 1 hour of testing
- Edit mode entry/exit < 100ms
- Memory overhead < 10MB for 2000 triangle mesh
- Other users consistently see placeholder

## Next Steps (Preview)
Once Step 1 is complete and stable:
- **Step 2**: Primitive mesh generation (box, cylinder, sphere)
- **Step 3**: Basic selection system (vertex, edge, face)
- **Step 4**: Transform tools (move, rotate, scale)

---

## Notes for Implementation

### Key Firestorm/SL Classes to Study
- `LLVOVolume` - Main mesh/prim object class
- `LLVolume` - Geometric data container
- `LLVolumeFace` - Per-face mesh data
- `LLSelectMgr` - Selection system
- `LLFloater` - Base UI window class
- `LLViewerObject` - Base object class

### Useful Existing Examples
- `LLFloaterTools` - Build tool floater
- `LLToolCompGun` - Tool that modifies viewport behavior
- `LLManipTranslate` - Example of 3D manipulation
- `llvolume.cpp::createVolumeFacesFromStream()` - Mesh data parsing

### Critical Files to Back Up
Before making changes, create backups of:
- `llviewermenu.cpp`
- `llviewerobject.cpp`
- `llvovolume.cpp`
- `menu_object.xml`
