**The goal for demo day is to use Vizor to (re)build, run & demonstrate (in VR?) a simple VR app live on stage. That app will be a simple home space creator.**

## General flow
* Start at editor
* Customise & generate a terrain-based home space with patch UI (and a non-scary number of patches)
* go into VR
* use some (Sixense?) controllers to add & place objects in the terrain environment eg flying animated birds (from Rome threejs) 
* have another user come up on stage with a phone who can view & faux-edit the graph too ? 

## Demo Design & Build Requirements

**New Code**
- [ ] Sixense controller plugin (if possible)

**Vizor 2D UI**
- [ ] new UI for main navbar
- [ ] Scene Editor Camera Controls (maybe not needed?)
- [ ] update the patch UI (or at least those parts needed for the demo) with a revised style
- [ ] create new high level patches as required
- [ ] design object & patch browser dialogues
- [ ] draggable values exposed on patch UI

**In-VR UI system**

- [ ] Object browser (use to add birds & tree to space)
- [ ] icons for menu 

**Objects**
- [ ] threejs animated birds with ability to auto-fly in randomised patterns above the space 
- [ ] sun / light source (moving?) and some clouds ?
- [ ] tree that can grow when added to space ?