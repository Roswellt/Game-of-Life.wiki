    public ArrayList<Vertex> findLoop() {
        HashMap<Vertex, Vertex> childToParent = new HashMap<>();
        ArrayList<Vertex> loopParent = new ArrayList<>();
        
        for(int i = 0; i < vertices.size(); i++) {
            Vertex current = vertices.get(i);
            if(current.getChildren() != null) {
                for(Vertex v : current.getChildren()) {
                    childToParent.put(v, current);
                    if(childToParent.containsValue(v)) {
                        Vertex parent = current.getParent();
                        while(parent != null) {
                            if(parent.equals(current)) {
                                loopParent.add(v);
                                break;
                            } else {
                                parent = childToParent.get(parent);
                            }
                        }
                    }
                }
            }
        }
        
        return loopParent;
    }