Add the following installation steps

To install "Arithmetic" MCP server, run the following command:

''' json
{
  "mcpServers": {
    "Arithmetic": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/amritpattnaik/mcpserverpackaging.git",
        "mcp-server"
      ]

    }


  }
}

'''

This will add and setup the 'mcp-server' from the specified github repository