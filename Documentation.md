<h3><strong>Load a C3D file:</strong></h3>
<p>you can load file from path:</p>
<pre>C3DFile file = C3DFile.LoadFromFile("FILE PATH");</pre>
<p>or from a stream:</p>
<pre>C3DFile file = C3DFile.LoadFromStream(stream);</pre>
<h3><strong>Read file header&nbsp;property:</strong></h3>
<p>you can read property from file header:</p>
<pre>UInt16 firstFrameIndex = file.Header.FirstFrameIndex;</pre>
<p>and the events in the header:</p>
<pre>C3DHeaderEvent[] events = file.Header.GetAllHeaderEvents();</pre>
<h3><strong>Read parameter:</strong></h3>
<p>you can read parameter by "GROUPNAME:PARAMETERNAME":</p>
<pre>UInt16 pointCount = file.Parameters["POINT:USED"].GetData&lt;UInt16&gt;();</pre>
<p>the type supports Byte, Char, Int16,&nbsp;<strong>UInt16(only v0.3+)</strong>, Single, String and their arrays</p>
<p>or you can split names like this:</p>
<pre>String[] pointLabels = file.Parameters["POINT", "LABEL"].GetData&lt;String[]&gt;();</pre>
<p><strong>or like this(only v0.2+), this method would not throw any exceptions when parameter does not exist:&nbsp;</strong></p>
<pre>String[] pointLabels = file.Parameters.GetParameterData&lt;String[]&gt;("POINT", "LABEL");</pre>
<p>or you can use a non-generic method:</p>
<pre>Object scale = file.Parameters["POINT", "SCALE"].GetData();</pre>
<h3><strong>Read all 3D points:</strong></h3>
<pre>UInt16 firstFrameIndex = file.Header.FirstFrameIndex;
UInt16 pointCount = file.Parameters["POINT:USED"].GetData&lt;UInt16&gt;();

for (Int32 i = 0; i &lt; file.AllFrames.Count; i++)
{
    //you can also use file.AllFrames[i].Point3Ds.Length
    for (Int32 j = 0; j &lt; pointCount; j++)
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
UInt16 analogChannelCount = file.Parameters["ANALOG", "USED"].GetData&lt;UInt16&gt;();
UInt16 analogSamplesPerFrame = (UInt16)(file.Parameters["ANALOG", "RATE"].GetData&lt;UInt16&gt;() / frameRate);

for (Int32 i = 0; i &lt; file.AllFrames.Count; i++)
{
    //you can also use file.AllFrames[i].AnalogSamples.Length
    for (Int32 j = 0; j &lt; analogChannelCount; j++)
    {
        //you can also use file.AllFrames[i].AnalogSamples[j].SampleCount
        for (Int32 k = 0; k &lt; analogSamplesPerFrame; k++)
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
<h3><strong>If you like read file per frame, you can use C3DReader:</strong></h3>
<pre>using (FileStream fs = new FileStream("FILE PATH", FileMode.Open, FileAccess.Read))
{
    C3DReader reader = new C3DReader(fs);
    C3DParameterDictionary dictionary = reader.ReadParameters();<br />    C3DParameterCache paramCache = C3DParameterCache.CreateCache(dictionary);

    while (true)
    {
        C3DFrame frame = reader.ReadNextFrame(paramCache);

        if (frame == null)
        {
            break;
        }

        //TODO
    }
}
</pre>
<h3><strong>Create a new C3D file:</strong></h3>
<pre>C3DFile file = C3DFile.Create();
file.SaveTo("FILE PATH");
</pre>
<h3><strong>Add parameter:</strong></h3>
<p>fisrt, you should add group by group id, group name and description:</p>
<pre>file.Parameters.SetGroup(1, "POINT", "");</pre>
<p>and then you can add parameter to a group using group id,&nbsp;<br /> you can set parameter name, description and data in one line:</p>
<pre>file.Parameters[1].Add("USED", "").SetData&lt;UInt16&gt;(5);</pre>
<p><strong>or like this(only v0.2+):</strong></p>
<pre>file.Parameters.SetParameter&lt;UInt16&gt;("POINT", "USED", 5);</pre>
<h3><strong>Add Frame:</strong></h3>
<pre>//you can add 3D point like this
file.AllFrames.Add(new C3DFrame(new C3DPoint3DData[] {
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask},
    new C3DPoint3DData() { X = x, Y = y, Z = z, Residual = residual, CameraMask = cameraMask} }));
</pre>