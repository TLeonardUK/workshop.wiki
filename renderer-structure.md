# Renderer Structure

## Overview

The rendering system is all contained within the workshop.renderer project. You may notice it is stored in tier1, this is intentional, its entirely isolated and self-contained, it has no knowledge of higher level engine functionality. 

The renderer is designed to be capable of being run entirely independently on its own thread without any data syncronization with the game/engine code. This allows it to not have to worry about any data conflicts.

The renderer is create and owned by the engine class, and can be retrieved with a call to engine::get_renderer().

The only way the game communicates with the renderer is through the render_command_queue which can be retrieved by calling renderer::get_command_queue. As the name suggests this command queue allows the game to enqueue a set of fixed commands - things like creating static meshes, destroying static meshes, changing their world location, etc. Each time the renderer is stepped by the engine, the commands in this queue are passed off to the background render job which processes them, updates its view of the world and renders a frame. This is the only communication the game has with the background render job, it is essentially write-only, state cannot be read back from it. See render_command_queue for a full list of commands the game can use to modify the render state.

## Render Systems
todo

## Render Passes
todo

## Rendering a frame
todo
