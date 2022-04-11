### A very simple example of use of the HeightPredictor class

            HeightPredictor predictor = new HeightPredictor(@"G:\Buildings\liechtenstein_training.txt", @"G:\Buildings\liechtenstein_test.txt", @"G:\Buildings\liechtenstein_heights.txt");
            predictor.Start();

### An example of use of the PBFOsmFile class

            PBFOsmFile osm = PBFOsmFile.CreateInstance(@"G:\OSMFiles\liechtenstein-latest.osm.pbf");
            string pathBuildings = @"G:\OSMFiles\liechtenstein-buildings.osm.pbf", pathTags = @"G:\OSMFiles\liechtenstein-buildings-tags.xml", pathHeights = @"G:\OSMFiles\liechtenstein-buildings-heights.xml";
            List<OsmGeo> elemsBuildings = osm.FilterByKeys(pathBuildings, new string[] { "building" }, false, false).ToList();
            OsmGeo[] elemsTags = osm.FilterByKeys(pathTags, new string[] { "building:" }, true);
            
            PBFOsmFile osm2 = PBFOsmFile.CreateInstance(pathBuildings);
            osm2.ToXmlFile(@"G:\OSMFiles\liechtenstein-buildings.xml");
            OsmGeo[] elemsHeights = osm2.FilterByKeys(pathHeights, new string[] { "height" }, true);
            PBFOsmFile.Concatenate(pathTags, pathHeights);

            elemsBuildings.AddRange(elemsTags.ToList());
            elemsBuildings.AddRange(elemsHeights.ToList());
            OsmGeo[] filtered = PBFOsmFile.DropDuplicates(elemsBuildings.ToArray());

            OsmGeo[] noDupls = osm.RejectSubDuplicates(@"G:\OSMFiles\liechtenstein-extract.xml", filtered);
            osm.WriteSubElemsTo(@"G:\OSMFiles\liechtenstein-buildings-nodes.xml", @"G:\OSMFiles\liechtenstein-buildings-ways.xml", @"G:\OSMFiles\liechtenstein-buildings-relations.xml", filtered);

### An example of use of the ObjectPicture class

            ObjectPicture picture = new ObjectPicture(@"G:\Buildings\cathedral-of-st-florin.jpg", Color.White, Color.Gray);
            ObjectPicture picture2 = new ObjectPicture(ObjectPicture.ToGrayscale(picture.ObjImage), Color.FromArgb(0, 0, 0), Color.FromArgb(25, 25, 25));
            picture2.ObjImage.Save(@"G:\Buildings\cathedral_florin_grayscale.jpg");
            Rectangle rect = picture.ObjRect;
            picture.Crop(new Rectangle(rect.X, rect.Y, picture.ObjWidth, picture.ObjHeight)).Save(@"G:\Buildings\cathedral_florin_cropped.jpg");

            double angleRad = 30 * Math.PI / 180;
            int w = picture2.ObjWidth, h = picture2.ObjHeight;
            (double w, double h)? sizeObjX = ObjectPicture.RotateObjX(w, h, angleRad), sizeObjY = ObjectPicture.RotateObjY(w, h, angleRad), sizeObjZ = ObjectPicture.RotateObjZ(w, h, angleRad);

            ObjectPicture.ApplySobelFilter(picture.ObjImage, 150, ColorComponent.Red).Save(@"G:\Buildings\cathedral_florin_sobel.jpg");
            picture.FindEdges(150, ColorComponent.Red).Save(@"G:\Buildings\cathedral_florin_edges.jpg");

            Console.WriteLine(picture.IdentifyObject(18, 150, ColorComponent.Red));