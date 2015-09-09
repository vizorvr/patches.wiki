* if you're matt, you can edit matt/graph without forking
* if anonymous or not matt, you can only fork it
* autosave saves periodically over matt/graph on the server, undo history is browser local
* if matt shares it to a registered user bob, bob can autosave over matt/graph

User can see all assets in all projects visible to him
* recent
* system
* shared
* own

* Technically, we have two new 'denormalized views' over the assets in GridFS: a GraphFiles, and a ProjectFiles, both updated when graphs change asset references
* Technically, sharing rights can be applied on Graph and Project levels
