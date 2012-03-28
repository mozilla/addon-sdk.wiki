This page describes linker process that will be used by cfx-js to build an
add-on manifest. Linker will perform multiple iterations of graph
refinements before reaching a final manifest format. Following sections
describe iterations and expected results:

## 1. Extraction of requirements

Linker takes add-on's `root` path and `entry` point module path (relative
to the add-on `root`) as an arguments and starts building a graph for the
given module. Linker reads module source, and extracts requirements to
spit out stream of requirement nodes:

    link('./main.js', './addon/')

    <stream
    {
      requirement: './utils',
      requirer: './main.js',
      root: './addon/'
    }
    {
      requirement: '@panel',
      requirer: './main.js',
      root: './addon/'
    }
    {
      requirement: '@devtools/scratchpad',
      requirer: './main.js',
      root: './addon/'
    }
    {
      requirement: 'fs',
      requirer: './main.js',
      root: './addon'
    }
    {
      requirement: 'tabs',
      requirer: './main.js',
      root: './addon',
    }
    {
      requirement: 'foo/bar',
      requirer: './main.js',
      root: './addon'
    }
    />

## Requirement type detection

In this iteration node of the generate graph are expanded to include
information about requirement type ('local', 'system', 'remote') and
expected paths:

    <stream
    {
      requirement: './utils',
      requirer: './main.js',
      root: './addon/',
      type: 'local',
      path: './utils.js'
    }
    {
      requirement: '@panel',
      requirer: './main.js',
      root: './addon/'
      type: 'system',
      path: './std/panel.js'
    }
    {
      requirement: '@devtools/scratchpad',
      requirer: './main.js',
      root: './addon/,
      type: 'system',
      path: './@devtools/scratchpad.js'
    }
    {
      requirement: 'fs',
      requirer: './main.js',
      root: './addon',
      type: 'external',
      path: './@modules/fs.js'
    }
    {
      requirement: 'tabs',
      requirer: './main.js',
      root: './addon',
      type: 'external',
      path: './@modules/tabs.js'
    }
    {
      requirement: 'foo/bar',
      requirer: './main.js',
      root: './addon',
      type: 'external',
      path: './@modules/foo/bar.js'
    }
    />

*Note: `path` on 'local' and 'external' nodes are relative to add-on
`root`. For 'system' nodes it is relative to an add-on SDK `lib`.*
 
## Locating requirements

In this iteration linker locates module requirements from graph in the
filesystem. This process is type specific, so requirements grpah is
fork-joined by a node types.

### local

Local requirements are located under the node `path` relative to the
add-on root. Nodes are expanded with an information of file existence:

    <stream
    {
      requirement: './utils',
      requirer: './main.js',
      root: './addon/',
      type: 'local',
      path: './utils.js',
      located: true
    }
    />
      
### system

System requirements are located under the node `path` relative to the
add-on SDK `lib`. Nodes are expanded with an information of file
existence:

    <stream
    {
      requirement: '@panel',
      requirer: './main.js',
      root: './addon/'
      type: 'system',
      path: './sdk/panel.js',
      located: true
    }
    {
      requirement: '@devtools/scratchpad',
      requirer: './main.js',
      root: './addon/,
      type: 'system',
      path: './devtools/scratchpad.js',
      located: false
    }
    />
    
### external

External dependencies are located under under the node `path` relative
to the add-on `root`. Nodes are expanded with an information of file
existence:

   <stream
   {
      requirement: 'fs',
      requirer: './main.js',
      root: './addon',
      type: 'external',
      path: './@modules/fs.js',
      located: true
    }
    {
      requirement: 'tabs',
      requirer: './main.js',
      root: './addon',
      type: 'external',
      path: './@modules/tabs.js',
      located: false
    }
    {
      requirement: 'foo/bar',
      requirer: './main.js',
      root: './addon',
      type: 'external',
      path: './@modules/foo/bar.js',
      located: false
    }
    />

## Requirement analyzes 