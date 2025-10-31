# codetouche
touche app
import { useState, useEffect } from "react";
import { supabase } from "@/integrations/supabase/client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Badge } from "@/components/ui/badge";
import { ArrowLeft, Plus, Trash2, MoveUp, MoveDown } from "lucide-react";
import { Link, useNavigate } from "react-router-dom";
import { toast } from "sonner";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";

interface LineoutStructure {
  id: string;
  name: string;
  size: number;
  nb_sauteurs: number;
  description: string | null;
}

type ElementType = 'zone' | 'sauteur' | 'feinte' | 'mouvement';

interface CodeElement {
  id: string;
  type: ElementType;
  value: number;
  label: string;
}

const StaffLineout = () => {
  const navigate = useNavigate();
  const [structures, setStructures] = useState<LineoutStructure[]>([]);
  const [selectedStructure, setSelectedStructure] = useState<LineoutStructure | null>(null);
  
  // Mode construction dynamique
  const [codeElements, setCodeElements] = useState<CodeElement[]>([]);
  const [newStructureName, setNewStructureName] = useState("");
  const [newStructureSize, setNewStructureSize] = useState<number>(7);
  const [newStructureNbSauteurs, setNewStructureNbSauteurs] = useState<number>(3);
  const [newStructureDescription, setNewStructureDescription] = useState("");
  
  const [loading, setLoading] = useState(false);
  const [isAuthenticated, setIsAuthenticated] = useState(false);

  useEffect(() => {
    checkAuth();
    fetchStructures();
  }, []);

  const checkAuth = async () => {
    const { data: { session } } = await supabase.auth.getSession();
    setIsAuthenticated(!!session);
  };

  const fetchStructures = async () => {
    try {
      const { data, error } = await supabase
        .from("lineout_structures")
        .select("*")
        .order("size", { ascending: true });

      if (error) throw error;
      setStructures(data || []);
      
      if (data && data.length > 0) {
        setSelectedStructure(data[0]);
      }
    } catch (error: any) {
      toast.error("Erreur lors du chargement des structures");
      console.error(error);
    }
  };

  const generateCode = (): string => {
    return codeElements.map(el => el.value).join('');
  };

  const addElement = (type: ElementType) => {
    const newElement: CodeElement = {
      id: Math.random().toString(36).substr(2, 9),
      type,
      value: type === 'zone' ? 3 : 1,
      label: type === 'zone' ? 'Zone' : 
             type === 'sauteur' ? 'Sauteur' :
             type === 'feinte' ? 'Feinte' : 'Mouvement'
    };
    setCodeElements([...codeElements, newElement]);
  };

  const removeElement = (id: string) => {
    setCodeElements(codeElements.filter(el => el.id !== id));
  };

  const updateElementValue = (id: string, value: number) => {
    setCodeElements(codeElements.map(el => 
      el.id === id ? { ...el, value } : el
    ));
  };

  const moveElementUp = (index: number) => {
    if (index === 0) return;
    const newElements = [...codeElements];
    [newElements[index - 1], newElements[index]] = [newElements[index], newElements[index - 1]];
    setCodeElements(newElements);
  };

  const moveElementDown = (index: number) => {
    if (index === codeElements.length - 1) return;
    const newElements = [...codeElements];
    [newElements[index], newElements[index + 1]] = [newElements[index + 1], newElements[index]];
    setCodeElements(newElements);
  };

  const handleCreateStructure = async () => {
    if (!isAuthenticated) {
      toast.error("Vous devez être connecté");
      navigate("/auth");
      return;
    }

    if (!newStructureName.trim()) {
      toast.error("Nom de structure requis");
      return;
    }

    if (newStructureSize < 3 || newStructureSize > 15) {
      toast.error("Taille invalide (3-15)");
      return;
    }

    if (newStructureNbSauteurs < 1 || newStructureNbSauteurs > newStructureSize) {
      toast.error("Nombre de sauteurs invalide");
      return;
    }

    setLoading(true);

    try {
      const { data, error } = await supabase
        .from("lineout_structures")
        .insert({
          name: newStructureName,
          size: newStructureSize,
          nb_sauteurs: newStructureNbSauteurs,
          description: newStructureDescription || null
        })
        .select()
        .single();

      if (error) throw error;

      toast.success("Structure créée avec succès !");
      setStructures([...structures, data]);
      setSelectedStructure(data);
      
      // Reset form
      setNewStructureName("");
      setNewStructureSize(7);
      setNewStructureNbSauteurs(3);
      setNewStructureDescription("");
    } catch (error: any) {
      toast.error("Erreur lors de la création");
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  const handleCreateCall = async () => {
    if (!isAuthenticated) {
      toast.error("Vous devez être connecté");
      navigate("/auth");
      return;
    }

    if (!selectedStructure) {
      toast.error("Sélectionnez ou créez une structure");
      return;
    }

    if (codeElements.length === 0) {
      toast.error("Ajoutez au moins un élément au code");
      return;
    }

    const code = generateCode();
    
    // Valider les valeurs
    const zoneElement = codeElements.find(el => el.type === 'zone');
    const sauteurElement = codeElements.find(el => el.type === 'sauteur');
    
    if (!zoneElement || !sauteurElement) {
      toast.error("Le code doit contenir au moins une zone et un sauteur");
      return;
    }

    setLoading(true);

    try {
      const { error } = await supabase
        .from("lineout_calls")
        .insert({
          structure_id: selectedStructure.id,
          code,
          zone_a: zoneElement.value,
          sauteur_pos: sauteurElement.value,
          feinte_pos: null,
          double_feinte_pos: null,
          is_validated: true
        });

      if (error) throw error;

      toast.success("Appel créé avec succès !");
      setCodeElements([]);
    } catch (error: any) {
      toast.error("Erreur lors de la création");
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-background">
      <div className="container mx-auto px-4 py-8 max-w-6xl">
        <div className="flex items-center gap-4 mb-8">
          <Link to="/">
            <Button variant="outline" size="icon">
              <ArrowLeft className="h-4 w-4" />
            </Button>
          </Link>
          <h1 className="text-4xl font-bold text-primary">Interface Staff - Touche</h1>
        </div>

        <Tabs defaultValue="create-call" className="space-y-6">
          <TabsList className="grid w-full grid-cols-2">
            <TabsTrigger value="create-call">Créer un appel</TabsTrigger>
            <TabsTrigger value="create-structure">Créer une structure</TabsTrigger>
          </TabsList>

          <TabsContent value="create-call" className="space-y-6">
            <Card>
              <CardHeader>
                <CardTitle>Structure</CardTitle>
                <CardDescription>Sélectionnez ou créez une structure</CardDescription>
              </CardHeader>
              <CardContent>
                <Select
                  value={selectedStructure?.id}
                  onValueChange={(value) => {
                    const structure = structures.find((s) => s.id === value);
                    setSelectedStructure(structure || null);
                  }}
                >
                  <SelectTrigger>
                    <SelectValue placeholder="Sélectionner une structure" />
                  </SelectTrigger>
                  <SelectContent className="bg-popover">
                    {structures.map((structure) => (
                      <SelectItem key={structure.id} value={structure.id}>
                        {structure.name} ({structure.size} joueurs, {structure.nb_sauteurs} sauteurs)
                      </SelectItem>
                    ))}
                  </SelectContent>
                </Select>

                {selectedStructure && (
                  <div className="mt-4 p-4 bg-primary/5 rounded-lg border border-primary/20">
                    <p className="text-sm">
                      <strong>Taille :</strong> {selectedStructure.size} joueurs
                    </p>
                    <p className="text-sm">
                      <strong>Sauteurs :</strong> {selectedStructure.nb_sauteurs}
                    </p>
                    {selectedStructure.description && (
                      <p className="text-sm">
                        <strong>Description :</strong> {selectedStructure.description}
                      </p>
                    )}
                  </div>
                )}
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>Composer le code tactique</CardTitle>
                <CardDescription>
                  Ajoutez des éléments dans l'ordre que vous souhaitez
                </CardDescription>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="flex flex-wrap gap-2">
                  <Button
                    onClick={() => addElement('zone')}
                    variant="outline"
                    size="sm"
                  >
                    <Plus className="h-4 w-4 mr-1" />
                    Zone
                  </Button>
                  <Button
                    onClick={() => addElement('sauteur')}
                    variant="outline"
                    size="sm"
                  >
                    <Plus className="h-4 w-4 mr-1" />
                    Sauteur
                  </Button>
                  <Button
                    onClick={() => addElement('feinte')}
                    variant="outline"
                    size="sm"
                  >
                    <Plus className="h-4 w-4 mr-1" />
                    Feinte
                  </Button>
                  <Button
                    onClick={() => addElement('mouvement')}
                    variant="outline"
                    size="sm"
                  >
                    <Plus className="h-4 w-4 mr-1" />
                    Mouvement
                  </Button>
                </div>

                {codeElements.length > 0 && (
                  <div className="space-y-3">
                    {codeElements.map((element, index) => (
                      <div
                        key={element.id}
                        className="flex items-center gap-3 p-3 bg-muted rounded-lg"
                      >
                        <div className="flex flex-col gap-1">
                          <Button
                            variant="ghost"
                            size="sm"
                            onClick={() => moveElementUp(index)}
                            disabled={index === 0}
                            className="h-6 w-6 p-0"
                          >
                            <MoveUp className="h-3 w-3" />
                          </Button>
                          <Button
                            variant="ghost"
                            size="sm"
                            onClick={() => moveElementDown(index)}
                            disabled={index === codeElements.length - 1}
                            className="h-6 w-6 p-0"
                          >
                            <MoveDown className="h-3 w-3" />
                          </Button>
                        </div>
                        
                        <Badge variant="secondary" className="min-w-24">
                          {element.label}
                        </Badge>
                        
                        <Input
                          type="number"
                          min={element.type === 'zone' ? 0 : 1}
                          max={element.type === 'zone' ? 9 : selectedStructure?.nb_sauteurs || 10}
                          value={element.value}
                          onChange={(e) => updateElementValue(element.id, parseInt(e.target.value) || 0)}
                          className="w-20"
                        />
                        
                        <span className="text-sm text-muted-foreground flex-1">
                          {element.type === 'zone' && `Distance: ${element.value * 10}m`}
                          {element.type === 'sauteur' && `Position ${element.value}`}
                          {element.type === 'feinte' && `Feinte position ${element.value}`}
                          {element.type === 'mouvement' && `Mouvement ${element.value}`}
                        </span>
                        
                        <Button
                          variant="ghost"
                          size="sm"
                          onClick={() => removeElement(element.id)}
                        >
                          <Trash2 className="h-4 w-4 text-destructive" />
                        </Button>
                      </div>
                    ))}
                  </div>
                )}

                {codeElements.length === 0 && (
                  <div className="text-center py-8 text-muted-foreground">
                    Ajoutez des éléments pour composer votre code tactique
                  </div>
                )}
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>Code final</CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="flex items-center justify-center p-8 bg-primary/5 rounded-lg border-2 border-primary/20">
                  <div className="text-center">
                    <p className="text-sm text-muted-foreground mb-2">Code généré :</p>
                    <p className="text-5xl font-bold text-primary tracking-wider">
                      {generateCode() || "---"}
                    </p>
                    <p className="text-xs text-muted-foreground mt-2">
                      {codeElements.length} élément(s)
                    </p>
                  </div>
                </div>

                <Button
                  onClick={handleCreateCall}
                  disabled={loading || codeElements.length === 0 || !selectedStructure}
                  className="w-full"
                  size="lg"
                >
                  {loading ? "Création..." : "Créer l'appel"}
                </Button>
              </CardContent>
            </Card>
          </TabsContent>

          <TabsContent value="create-structure" className="space-y-6">
            <Card>
              <CardHeader>
                <CardTitle>Nouvelle structure</CardTitle>
                <CardDescription>
                  Créez une structure personnalisée selon vos besoins
                </CardDescription>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="space-y-2">
                  <Label htmlFor="structure-name">Nom de la structure</Label>
                  <Input
                    id="structure-name"
                    placeholder="Ex: 4-2-4, Custom Formation..."
                    value={newStructureName}
                    onChange={(e) => setNewStructureName(e.target.value)}
                  />
                </div>

                <div className="grid md:grid-cols-2 gap-4">
                  <div className="space-y-2">
                    <Label htmlFor="structure-size">Nombre total de joueurs</Label>
                    <Input
                      id="structure-size"
                      type="number"
                      min="3"
                      max="15"
                      value={newStructureSize}
                      onChange={(e) => setNewStructureSize(parseInt(e.target.value) || 3)}
                    />
                    <p className="text-xs text-muted-foreground">
                      Entre 3 et 15 joueurs
                    </p>
                  </div>

                  <div className="space-y-2">
                    <Label htmlFor="structure-sauteurs">Nombre de sauteurs</Label>
                    <Input
                      id="structure-sauteurs"
                      type="number"
                      min="1"
                      max={newStructureSize}
                      value={newStructureNbSauteurs}
                      onChange={(e) => setNewStructureNbSauteurs(parseInt(e.target.value) || 1)}
                    />
                    <p className="text-xs text-muted-foreground">
                      Maximum: {newStructureSize}
                    </p>
                  </div>
                </div>

                <div className="space-y-2">
                  <Label htmlFor="structure-description">Description (optionnel)</Label>
                  <Input
                    id="structure-description"
                    placeholder="Ex: Formation offensive, défensive..."
                    value={newStructureDescription}
                    onChange={(e) => setNewStructureDescription(e.target.value)}
                  />
                </div>

                <div className="p-4 bg-primary/5 rounded-lg border border-primary/20">
                  <p className="text-sm font-medium mb-2">Aperçu de la structure :</p>
                  <div className="space-y-1">
                    <p className="text-sm">
                      <strong>Nom :</strong> {newStructureName || "À définir"}
                    </p>
                    <p className="text-sm">
                      <strong>Joueurs :</strong> {newStructureSize}
                    </p>
                    <p className="text-sm">
                      <strong>Sauteurs :</strong> {newStructureNbSauteurs}
                    </p>
                    <p className="text-sm">
                      <strong>Lifteurs :</strong> {newStructureSize - newStructureNbSauteurs}
                    </p>
                  </div>
                </div>

                <Button
                  onClick={handleCreateStructure}
                  disabled={loading || !newStructureName.trim()}
                  className="w-full"
                  size="lg"
                >
                  {loading ? "Création..." : "Créer la structure"}
                </Button>
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>Structures existantes</CardTitle>
              </CardHeader>
              <CardContent>
                <div className="space-y-2">
                  {structures.map((structure) => (
                    <div
                      key={structure.id}
                      className="p-3 bg-muted rounded-lg flex justify-between items-center"
                    >
                      <div>
                        <p className="font-medium">{structure.name}</p>
                        <p className="text-sm text-muted-foreground">
                          {structure.size} joueurs • {structure.nb_sauteurs} sauteurs
                        </p>
                      </div>
                    </div>
                  ))}
                </div>
              </CardContent>
            </Card>
          </TabsContent>
        </Tabs>
      </div>
    </div>
  );
};

export default StaffLineout;
