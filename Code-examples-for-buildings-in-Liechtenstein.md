## A very simple example of use of the HeightPredictor class

Start a prediction of the heights of buildings by using a regression model.

            HeightPredictor predictor = new HeightPredictor(@"G:\Buildings\liechtenstein_training.txt", @"G:\Buildings\liechtenstein_test.txt", @"G:\Buildings\liechtenstein_heights.txt");
            predictor.Start();

## An example of use of the PBFOsmFile class

Filter OSM elements containing the tag key "building" (i.e. buildings) and "building:" (i.e. building attributes).

            PBFOsmFile osm = PBFOsmFile.CreateInstance(@"G:\OSMFiles\liechtenstein-latest.osm.pbf");
            string pathBuildings = @"G:\OSMFiles\liechtenstein-buildings.osm.pbf", pathTags = @"G:\OSMFiles\liechtenstein-buildings-tags.xml", pathHeights = @"G:\OSMFiles\liechtenstein-buildings-heights.xml";
            List<OsmGeo> elemsBuildings = osm.FilterByKeys(pathBuildings, new string[] { "building" }, false, false).ToList();
            OsmGeo[] elemsTags = osm.FilterByKeys(pathTags, new string[] { "building:" }, true);

Convert a file from PBFOsm to XML, filter OSM elements containing the tag key "height" (i.e. buildings with height), and concatenate these OSM elements with OSM elements corresponding to building attributes (because height is a building attribute).
            
            PBFOsmFile osm2 = PBFOsmFile.CreateInstance(pathBuildings);
            osm2.ToXmlFile(@"G:\OSMFiles\liechtenstein-buildings.xml");
            OsmGeo[] elemsHeights = osm2.FilterByKeys(pathHeights, new string[] { "height" }, true);
            PBFOsmFile.Concatenate(pathTags, pathHeights);

Add the OSM elements corresponding to the heights and attributes of buildings to the list of buildings, and drop duplicate elements from the list.

            elemsBuildings.AddRange(elemsTags.ToList());
            elemsBuildings.AddRange(elemsHeights.ToList());
            OsmGeo[] filtered = PBFOsmFile.DropDuplicates(elemsBuildings.ToArray());

Write sub-elements from the filtered list of buildings to separate XML files corresponding to sub-nodes, sub-ways and sub-relations of buildings.

            osm.WriteSubElemsTo(@"G:\OSMFiles\liechtenstein-buildings-nodes.xml", @"G:\OSMFiles\liechtenstein-buildings-ways.xml", @"G:\OSMFiles\liechtenstein-buildings-relations.xml", filtered);

If there are any, reject duplicate elements in the source file (includes all OSM elements in Liechtenstein) by comparing to each sub-element of buildings and write the result to a new XML file.

            OsmGeo[] noDupls = osm.RejectSubDuplicates(@"G:\OSMFiles\liechtenstein-extract.xml", filtered);

## An example of use of the ObjectPicture class

Convert the picture of a building to grayscale, save it, and crop the original picture before saving it.

            ObjectPicture picture = new ObjectPicture(@"G:\Buildings\cathedral-of-st-florin.jpg", Color.White, Color.Gray);
            ObjectPicture picture2 = new ObjectPicture(ObjectPicture.ToGrayscale(picture.ObjImage), Color.FromArgb(0, 0, 0), Color.FromArgb(25, 25, 25));
            picture2.ObjImage.Save(@"G:\Buildings\cathedral_florin_grayscale.jpg");
            Rectangle rect = picture.ObjRect;
            picture.Crop(new Rectangle(rect.X, rect.Y, picture.ObjWidth, picture.ObjHeight)).Save(@"G:\Buildings\cathedral_florin_cropped.jpg");

Compute the real size of the building in rotation along x, y and z axis on the picture.

            double angleRad = 30 * Math.PI / 180;
            int w = picture2.ObjWidth, h = picture2.ObjHeight;
            (double w, double h)? sizeObjX = ObjectPicture.RotateObjX(w, h, angleRad), sizeObjY = ObjectPicture.RotateObjY(w, h, angleRad), sizeObjZ = ObjectPicture.RotateObjZ(w, h, angleRad);

Apply Sobel filter to the original picture, save the filtered image, and find edges in the original picture (i.e. find contours of the building) before saving it.

            ObjectPicture.ApplySobelFilter(picture.ObjImage, 150, ColorComponent.Red).Save(@"G:\Buildings\cathedral_florin_sobel.jpg");
            picture.FindEdges(150, ColorComponent.Red).Save(@"G:\Buildings\cathedral_florin_edges.jpg");

Identify contours of the building in the original picture and print the estimated size of the building.

            Console.WriteLine(picture.IdentifyObject(18, 150, ColorComponent.Red));