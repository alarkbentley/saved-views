---
"@itwin/saved-views-react": minor
---

Add optional `seedViewState` setting to `createViewState`, `createViewStateProps` and `applySavedView`. When the provided `ViewState` matches the Saved View type (`SpatialViewState` for iTwin3d, `DrawingViewState` for iTwinDrawing, `SheetViewState` for iTwinSheet), it is used as the seed instead of querying the iModel for a default view, so callers can reuse an existing view or load the seed in parallel with fetching Saved View data. A seed of a different class is ignored.
