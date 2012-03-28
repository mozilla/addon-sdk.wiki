# Linker process description

## Extraction of requirements

Linker takes add-on's `root` path and `entry` point module path (relative to the
add-on `root`) as an argument and starts building a graph from the entry point
module. Linker reads module source, extract requirements and spits out stream of
requirement nodes in it's initial form:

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
    />

## Requirement type detection

In the second face types of requirements are detected and nodes are expanded to
carry type specific information:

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
      path: './@std/@panel.js'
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
    />

## Locating requirements

In the third iteration linker tries to locate module requirements in the
filesystem. This process is requirement type specific so requirements stream
is fork / joined by type.

### local

Local requirements are resolved to a requirer module path. In this face
requirement nodes are expanded with metadata of module existence:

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

System modules are resolved in the `lib` directory 

    <stream
    {
      requirement: '@panel',
      requirer: './main.js',
      root: './addon/'
      type: 'system',
      path: './sdk/panel.js',
      located: false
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
    
