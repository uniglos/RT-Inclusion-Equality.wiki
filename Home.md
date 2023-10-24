# Welcome to the Visual Novel Tool Wiki!

Welcome to the official wiki for the Visual Novel Tool. This wiki contains a quick tutorial and node references.

## Table of Contents
- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Nodes](#nodes)
- [Nodes](#node-customisation)

## Introduction

The Visual Novel Tool is used to create visual novels using the Unity Game Engine and Xnode graph editor. 

## Getting Started

To create a new visual novel story, right click in the assets panel and select Create/DialogueGraph. This will create a new Dialogue Graph Window. On the left hand side will be another panel, this is the "Inspector" where the you can change settings of the nodes when selected. 

To create a node in the graph window right click in the graph editor window and a menu will appear. This menu will include settings for creating nodes, displaying the inspector panel and show the node settings. Create a Start Node and create another Node. 

To create a connection between the two nodes, drag from exit of Start Node into the Entry of the other node. Press play inside the Unity Editor and the graph will run between the nodes. 

## Nodes

#### Start Node

Where the graph will begin at.

#### Dialogue Node

A Node which runs dialogue until the icon is pressed.

#### Question Node

A Node which runs dialogue and allows questions to be asked. 

#### Background Node

A Node which will allow the background to be changed.

#### Characters Node

A Node which will allow images in the left, right and centre positions. 

#### Audio Node

A Node which will play a given sound.

## Node-Customisation

All nodes can be customised using the Node Inspector. Each node supports its own customisation settings, when selected in the graph editor the Node Inspector Panel will be updated. Here you can change the settings to better suite your needs. 
Note: Colour does not save when Unity is closed.