<h3><strong>Load a C3D file:</strong></h3>
<pre>//you can load file from path
C3DFile file = C3DFile.LoadFromFile("FILE PATH");
//or from a stream
//C3DFile file = C3DFile.LoadFromStream(stream);</pre>
<h3><strong>If you like read file per frame, you can use C3DReader:</strong></h3>
<pre>using (FileStream fs = new FileStream("FILE PATH", FileMode.Open, FileAccess.Read))
{
    C3DReader reader = new C3DReader(fs);
    C3DParameterDictionary dictionary = reader.ReadParameters();

    while (true)
    {
        C3DFrame frame = reader.ReadNextFrame(dictionary);

        if (frame == null)
        {
            break;
        }

        //do something
    }
}
</pre>
<h3><strong>Read file header&nbsp;property:</strong></h3>
<pre>//you can read property from file header
Int16 firstFrameIndex = file.Header.FirstFrameIndex;
//and the events
C3DHeaderEvent[] events = file.Header.GetAllHeaderEvents();</pre>
<h3><strong>Read parameter:</strong></h3>
<pre>//you can read parameter by "GROUPNAME:PARAMETERNAME"
Int16 pointCount = file.Parameters["POINT:USED"].GetData&lt;Int16&gt;();
//or you can split names like this
String[] pointLabels = file.Parameters["POINT", "LABEL"].GetData&lt;String[]&gt;();
<strong>//or like this(only v0.2+)</strong>
String[] pointLabels = file.Parameters.GetParameterData&lt;String[]&gt;("POINT", "LABEL");
//or you can use a non-generic method
var scale = file.Parameters["POINT", "SCALE"].GetData();
</pre>
<h3><strong>Read all 3D points:</strong></h3>
<pre>Int16 firstFrameIndex = file.Header.FirstFrameIndex;
Int16 pointCount = file.Parameters["POINT:USED"].GetData&lt;Int16&gt;();

for (Int16 i = 0; i &lt; file.AllFrames.Count; i++)
{
    //you can also use file.AllFrames[i].Point3Ds.Length
    for (Int16 j = 0; j &lt; pointCount; j++)
    {
        Console.WriteLine("Frame {0} : X = {1}, Y = {2}, Z = {3}",
            firstFrameIndex + i,
            file.AllFrames[i].Point3Ds[j].X,
            file.AllFrames[i].Point3Ds[j].Y ,
            file.AllFrames[i].Point3Ds[j].Z);
        //or you can use this method
        Console.WriteLine("Frame {0} : X = {1}, Y = {2}, Z = {3}",
            firstFrameIndex + i,
            file.AllFrames.Get3DPoint(i, j).X,
            file.AllFrames.Get3DPoint(i, j).Y,
            file.AllFrames.Get3DPoint(i, j).Z);
    }
}
</pre>
<h3><strong>Read all analog points:</strong></h3>
<pre>Single frameRate = file.Parameters["POINT", "RATE"].GetData&lt;Single&gt;();
Int16 analogChannelCount = file.Parameters["ANALOG", "USED"].GetData&lt;Int16&gt;();
Int16 analogSamplesPerFrame = (Int16)(file.Parameters["ANALOG", "RATE"].GetData&lt;Int16&gt;() / frameRate);

for (Int16 i = 0; i &lt; file.AllFrames.Count; i++)
{
    //you can also use file.AllFrames[i].AnalogSamples.Length
    for (Int16 j = 0; j &lt; analogChannelCount; j++)
    {
        //you can also use file.AllFrames[i].AnalogSamples[j].SampleCount
        for (Int16 k = 0; k &lt; analogSamplesPerFrame; k++)
        {
            Console.WriteLine("Frame {0}, Sample {1} : {2}",
                firstFrameIndex + i, j + 1,
                file.AllFrames[i].AnalogSamples[j][k]);
            //or this method
            Console.WriteLine("Frame {0}, Sample {1} : {2}",
                firstFrameIndex + i, j + 1,
                file.AllFrames.GetAnalogSample(i, j)[k]);
        }
    }
}
</pre>
<h3><strong>Create a new C3D file:</strong></h3>
<pre>C3DFile file = C3DFile.Create();
file.SaveTo("FILE PATH");
</pre>
<h3><strong>Add parameter:</strong></h3>
<pre>//you can add group by group id, group name and description
file.Parameters.AddGroup(1, "POINT", "");
//and then you can add parameter to a group using group id
//you can set parameter name, description and data in one line
file.Parameters[1].Add("USED", "").SetData&lt;Int16&gt;(5);
<strong>//or like this(only v0.2+)</strong>
file.Parameters.SetParameter&lt;Int16&gt;("POINT", "USED", 5);
</pre>
<h3><strong>Add Frame:</strong></h3>
<pre>//you can add 3D point like this
file.AllFrames.Add(new C3DFrame(new C3DPoint3DData[] {
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask} }));
</pre>