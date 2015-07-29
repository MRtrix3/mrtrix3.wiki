- **AmbientIntensity**<br>
    _default: 0.6_<br>
    The default intensity for the ambient light in OpenGL renders 

- **Analyse.LeftToRight**<br>
    _default: 0 (false)_<br>
    A boolean value to indicate whether images in Analyse format should be assumed to be in LAS orientation (default) or RAS (when this is option is turned on). 

- **BValueScaling**<br>
    _default: 1 (true)_<br>
    specifies whether the b-values should be scaled by the squared norm of the gradient vectors when loading a DW gradient scheme. This is commonly required to correctly interpret images acquired on scanners that nominally only allow a single b-value, as the common workaround is to scale the gradient vectors to modulate the actual b-value. 

- **BValueScaling**<br>
    _default: yes_<br>
    specifies whether b-values should be scaled according the DW gradient amplitudes - see the -bvalue_scaling option for details. 

- **BZeroThreshold**<br>
    _default: 10.0_<br>
    specifies the b-value threshold for determining those image volumes that correspond to b=0 

- **BackgroundColor**<br>
    _default: 1,1,1 (white)_<br>
    The default colour to use for the background in OpenGL panels, notably the SH viewer. 

- **ConnectomeEdgeAssociatedAlphaMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the transparency of edges connected to one selected node 

- **ConnectomeEdgeAssociatedColour**<br>
    _default: 0.0,0.0,0.0_<br>
    The colour mixed in to edges connected to one currently selected node 

- **ConnectomeEdgeAssociatedColourFade**<br>
    _default: 0.5_<br>
    The fraction of the colour of an edge connected to one selected node determined by the fixed colour 

- **ConnectomeEdgeAssociatedSizeMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the size of edges connected to one selected node 

- **ConnectomeEdgeOtherAlphaMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the transparency of edges not connected to any selected node 

- **ConnectomeEdgeOtherColour**<br>
    _default: 0.0,0.0,0.0_<br>
    The colour mixed in to edges not connected to any currently selected node 

- **ConnectomeEdgeOtherColourFade**<br>
    _default: 0.75_<br>
    The fraction of the colour of an edge not connected to any selected node determined by the fixed colour 

- **ConnectomeEdgeOtherSizeMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the size of edges not connected to any selected node 

- **ConnectomeEdgeOtherVisibilityOverride**<br>
    _default: true_<br>
    Whether or not to force invisibility of edges not connected to any selected node 

- **ConnectomeEdgeSelectedAlphaMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the transparency of edges connected to two selected nodes 

- **ConnectomeEdgeSelectedColour**<br>
    _default: 0.9,0.9,1.0_<br>
    The colour used to highlight the edges connected to two currently selected nodes 

- **ConnectomeEdgeSelectedColourFade**<br>
    _default: 0.5_<br>
    The fraction of the colour of an edge connected to two selected nodes determined by the fixed selection highlight colour 

- **ConnectomeEdgeSelectedSizeMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the size of edges connected to two selected nodes 

- **ConnectomeEdgeSelectedVisibilityOverride**<br>
    _default: false_<br>
    Whether or not to force visibility of edges connected to two selected nodes 

- **ConnectomeNodeAssociatedAlphaMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the transparency of nodes associated with a selected node 

- **ConnectomeNodeAssociatedColour**<br>
    _default: 0.0,0.0,0.0_<br>
    The colour mixed in to those nodes associated with any selected node 

- **ConnectomeNodeAssociatedColourFade**<br>
    _default: 0.5_<br>
    The fraction of the colour of an associated node determined by the fixed associated highlight colour 

- **ConnectomeNodeAssociatedSizeMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the size of nodes associated with a selected node 

- **ConnectomeNodeOtherAlphaMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the transparency of nodes not currently selected nor associated with a selected node 

- **ConnectomeNodeOtherColour**<br>
    _default: 0.0,0.0,0.0_<br>
    The colour mixed in to those nodes currently not selected nor associated with any selected node 

- **ConnectomeNodeOtherColourFade**<br>
    _default: 0.75_<br>
    The fraction of the colour of an unselected, non-associated node determined by the fixed not-selected highlight colour 

- **ConnectomeNodeOtherSizeMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the size of nodes not currently selected nor associated with a selected node 

- **ConnectomeNodeOtherVisibilityOverride**<br>
    _default: false_<br>
    Whether or not nodes are forced to be invisible when not selected or associated with any selected node 

- **ConnectomeNodeSelectedAlphaMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the transparency of selected nodes 

- **ConnectomeNodeSelectedColour**<br>
    _default: 1.0,1.0,1.0_<br>
    The colour used to highlight those nodes currently selected 

- **ConnectomeNodeSelectedColourFade**<br>
    _default: 0.75_<br>
    The fraction of the colour of a selected node determined by the fixed selection highlight colour 

- **ConnectomeNodeSelectedSizeMultiplier**<br>
    _default: 1.0_<br>
    The multiplicative factor to apply to the size of selected nodes 

- **ConnectomeNodeSelectedVisibilityOverride**<br>
    _default: true_<br>
    Whether or not nodes are forced to be visible when selected 

- **DiffuseIntensity**<br>
    _default: 0.3_<br>
    The default intensity for the diffuse light in OpenGL renders 

- **FailOnWarn**<br>
    _default: 0 (false)_<br>
    A boolean value specifying whether MRtrix applications should abort as soon as any (otherwise non-fatal) warning is issued. 

- **HelpCommand**<br>
    _default: less_<br>
    the command to use to display each command's help page (leave empty to send directly to the terminal). 

- **IconSize**<br>
    _default: 24_<br>
    The size of the icons in the main MRView toolbar. 

- **ImageBackgroundColour**<br>
    _default: 0,0,0 (black)_<br>
    

- **InitialToolBarPosition**<br>
    _default: top_<br>
    The starting position of the MRView toolbar. Valid values are: top, bottom, left, right. 

- **LightPosition**<br>
    _default: 1,1,3_<br>
    The default position vector to use for the light in OpenGL renders 

- **MRViewColourBarHeight**<br>
    _default: 100_<br>
    The height of the colourbar in MRView, in pixels. 

- **MRViewColourBarInset**<br>
    _default: 20_<br>
    How far away from the edge of the main window to place the colourbar in MRView, in pixels. 

- **MRViewColourBarPosition**<br>
    _default: bottomright_<br>
    The position of the colourbar within the main window in MRView. Valid values are: bottomleft, bottomright, topleft, topright. 

- **MRViewColourBarTextOffset**<br>
    _default: 10_<br>
    How far away from the colourbar to place the associated text, in pixels. 

- **MRViewColourBarWidth**<br>
    _default: 20_<br>
    The width of the colourbar in MRView, in pixels. 

- **MRViewColourHorizontalPadding**<br>
    _default: 100_<br>
    The width in pixels between horizontally adjacent colour bars 

- **MRViewDockFloating**<br>
    _default: 0 (false)_<br>
    Whether Tools should start docked in the main window, or floating (detached from the main window). 

- **MRViewFocusModifierKey**<br>
    _default: meta (cmd on MacOSX)_<br>
    modifier key to select focus mode in MRView. Valid choices include shift, alt, ctrl, meta (on MacOSX: shift, alt, ctrl, cmd). 

- **MRViewMaxNumColourmapRows**<br>
    _default: 3_<br>
    The maximal number of rows used to layout a collection of rendered colourbars Note, that all tool-specific colourbars will form a single collection. 

- **MRViewMoveModifierKey**<br>
    _default: shift_<br>
    modifier key to select move mode in MRView. Valid choices include shift, alt, ctrl, meta (on MacOSX: shift, alt, ctrl, cmd). 

- **MRViewRotateModifierKey**<br>
    _default: ctrl_<br>
    modifier key to select rotate mode in MRView. Valid choices include shift, alt, ctrl, meta (on MacOSX: shift, alt, ctrl, cmd). 

- **MRViewToolFontSize**<br>
    _default: 2 points less than the standard system font_<br>
    The point size for the font to use in MRView Tools. 

- **MRViewToolsColourBarPosition**<br>
    _default: topright_<br>
    The position of all visible tool colourbars within the main window in MRView. Valid values are: bottomleft, bottomright, topleft, topright. 

- **MSAA**<br>
    _default: 0 (false)_<br>
    How many samples to use for multi-sample anti-aliasing (to improve display quality). 

- **NIFTI.AllowBitwise**<br>
    _default: 0 (false)_<br>
    A boolean value to indicate whether bitwise storage of binary data is permitted (most 3rd party software packages don't support bitwise data). If false (the default), data will be stored using more widely supported unsigned 8-bit integers. 

- **NeedOpenGLCoreProfile**<br>
    _default: 1 (true)_<br>
    Whether the creation of an OpenGL 3.3 context requires it to be a core profile (needed on newer versions of the ATI drivers on Linux, for instance). 

- **NumberOfThreads**<br>
    _default: number of threads provided by hardware_<br>
    set the default number of CPU threads to use for multi-threading. 

- **NumberOfUndos**<br>
    _default: 16_<br>
    The number of undo operations permitted in the MRView ROI editor tool 

- **ObjectColor**<br>
    _default: 1,1,0 (yellow)_<br>
    The default colour to use for objects (i.e. SH glyphs) when not colouring by direction. 

- **SparseDataInitialSize**<br>
    _default: 16777216_<br>
    initial buffer size for data in MRtrix sparse image format file (in bytes). 

- **SpecularExponent**<br>
    _default: 1_<br>
    The default exponent for the specular light in OpenGL renders 

- **SpecularIntensity**<br>
    _default: 0.4_<br>
    The default intensity for the specular light in OpenGL renders 

- **TerminalColor**<br>
    _default: 1 (true)_<br>
    A boolean value to indicate whether colours should be used in the terminal. 

- **TmpFileDir**<br>
    _default: `/tmp` (on Unix), `.` (on Windows)_<br>
    The prefix for temporary files (as used in pipelines). By default, these files get written to the current folder, which may cause performance issues when operating over distributed file systems. In this case, it may be better to specify `/tmp/` here. 

- **TmpFilePrefix**<br>
    _default: `mrtrix-tmp-`_<br>
    The prefix to use for the basename of temporary files. This will be used to generate a unique filename for the temporary file, by adding random characters to this prefix, followed by a suitable suffix (depending on file type). Note that this prefix can also be manipulated using the `MRTRIX_TMPFILE_PREFIX` environment variable, without editing the config file. 

- **ToolbarStyle**<br>
    _default: 2_<br>
    The style of the main toolbar buttons in MRView. See Qt's documentation for Qt::ToolButtonStyle. 

- **TrackWriterBufferSize**<br>
    _default: 16777216_<br>
    The size of the write-back buffer (in bytes) to use when writing track files. MRtrix will store the output tracks in a relatively large buffer to limit the number of write() calls, avoid associated issues such as file fragmentation. 

- **VSync**<br>
    _default: 0 (false)_<br>
    Whether the screen update should synchronise with the monitor's vertical refresh (to avoid tearing artefacts). 

