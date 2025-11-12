# Validate Shares Received as Compact Blocks

```mermaid
sequenceDiagram
box Node A
	participant BA as bitcoin node
	participant PA as P2Poolv2 node
end
box Node B
	participant PB as P2Poolv2 node
	participant BB as bitcoin node
end
PA ->> BA: GetBlockTemplate
BA ->> PA: Template
PA ->> PA: Store Template

```
