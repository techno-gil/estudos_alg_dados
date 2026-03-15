AVL Tree implementation in Rust focusing on efficient memory management. 
It uses Option<Box<Node>> and the .take() method to perform rotations and binary search while respecting Rust's ownership rules.
Designed to ensure O(log n) performance through height-based auto-balancing.
