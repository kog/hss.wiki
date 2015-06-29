One of the reviewers was curious about memory usage, specifically to make sure that we were not buffering the full file (despite the lovely README.md I wrote (sadface)).

I went ahead and cobbled together a testcase:

```
/**
 * Tests sending a 1GB file.
 */
@Test
public void test1GigFile() throws Exception
{
   final String inputFileName = String.format("/tmp/%s-input", _uuid);
   final File inputFile = new File(inputFileName);

   // Dump a 1 gig file from /dev/urandom. This is going to take at least 60 seconds, so go get some coffee.
   final long generationStartTime = System.currentTimeMillis();
   final Process process = Runtime.getRuntime().exec(String.format("dd if=/dev/urandom of=%s count=2 bs=512m", inputFileName));

   Assert.assertThat(process.waitFor(), is(0));

   System.out.println(String.format("Took %,d milliseconds to generate random file.", System.currentTimeMillis() - generationStartTime));

   // Grab the original MD5 of the file.
   String originalMd5;

   try (final InputStream input = new FileInputStream(inputFile))
   {
       originalMd5 = DigestUtils.md5Hex(input);
       System.out.println(String.format("Original file MD5: %s", originalMd5));
   }

   // Splat it on the server.
   final long uploadStartTime = System.currentTimeMillis();
   try (final InputStream input = new FileInputStream(inputFile))
   {
       final Response creationResponse = _client.path(String.format("/%s", _uuid))
                                                .queryParam("filters", "zip,encrypt,base64")
                                                .request()
                                                .post(Entity.entity(input, MediaType.APPLICATION_OCTET_STREAM_TYPE));

       // Make sure we got back our 201/CREATED.
       Assert.assertThat(creationResponse.getStatus(), is(Response.Status.CREATED.getStatusCode()));

       System.out.println(String.format("Upload took about %,d milliseconds.", System.currentTimeMillis() - uploadStartTime));
   }

   // Grab it back from the server.
   final Response getResponse = _client.path(String.format("/%s", _uuid))
                                            .queryParam("filters", "zip,encrypt,base64")
                                            .request()
                                            .get(Response.class);

   Assert.assertThat(getResponse.getStatus(), is(Response.Status.OK.getStatusCode()));

   // Make sure the MD5 matches.
   String newMd5;

   try (final InputStream input = getResponse.readEntity(InputStream.class))
   {
       newMd5 = DigestUtils.md5Hex(input);
       System.out.println(String.format("New file MD5: %s", originalMd5));
   }

   Assert.assertThat(originalMd5, is(newMd5));

   // And yes, this file is a gig.
   System.out.println(String.format("Original file size:: %,d", inputFile.length()));
   System.out.println(String.format("New file size: %,d", _file.length()));

   // Clean up our input file. If you want, remove the @After cleanup and check to make sure that we uploaded our file
   // to your satisfaction.
   FileUtils.deleteQuietly(inputFile);
}
```

Caveat emptor: won't work on Windows. If anyone cares, I'll swap dumping from /dev/urandom.

Jetty needs to already be running for this to work. For this I grabbed the latest Jetty dist and shoved it into /usr/local (with a symlink from the dist to /usr/local/jetty). I modified /usr/local/jetty/jetty.ini to set the GC to 256MB for Xmx (yes, I know), and added remote debugging. I also added `--module=jmx-remote` so that I could use JMX with RMI over TCP. I then modified /usr/local/jetty/etc/jetty-jmx-remote.xml to listen to port `8585`. 

The important part is that I now have a standard Jetty container with 256MB of RAM allocated. The test input file is 1GB, so 4x that size. If we had to buffer the entire file, we'd be in trouble. As if that weren't enough, I've also got some of the output from JConsole (see below). I can categorically state what I already knew from five or so years of Jersey experience: streams is streams yo.

Here's the evidence:

## VM Stats

Note the uptime, the max heap size etc. This was taken at the end of the tests as we only really care about the max memory/uptime. You'll see extra GC since I manually call it as part of the tests.

![VM Stats from JConsole](images/memory/vmstats.png)

## Here's the memory view before our tests

Again, at this point I have done nothing other than starting Jetty. Note we're at ~109MB of RAM used, 2 full generational collections and 11 Eden gen collections.

![JConsole memory prior to the test](images/memory/before-tests.png)

## Here's the memory after the first test run

Remember, this is after both an upload *and* a download, using *all* available filters (zip, encryption, base64).

![JConsole memory after first test](images/memory/after-test-1.png)

## And here's the second test run 

![JConsole memory after second test](images/memory/after-test-2.png)

## Third test run

![JConsole memory after third test](images/memory/after-test-3.png)

Note that there have been some Eden gen collections in here. I should probably have captured the size of it, but I'm not particularly worried. Note that we're actually down memory at this point.

## Manual full generational GC

Then I hit "perform GC" and run a full generational collection (Mark/Sweep, STW compaction etc - this is parallel oldgen. The collection takes .06 seconds to run, and drops our memory down to ~44MB. The left bar is old gen, the middle is Eden.

![JConsole memory after full generational collection](images/memory/after-gc.png)

## Ok, but what about...

I then ran another test run:

![JConsole memory after full generational collection and another test](images/memory/after-test-4-after-gc1.png)

Which then brought our memory usage back up (but did not invoke an Eden collection). Just to make sure... I triggered another GC event (note the increase in MarkSweep/Scavenge counters):

![JConsole memory second full generational collection](images/memory/after-gc2.png)

## Conclusion

I know this is a bit of overkill to demonstrate we're not eating the heap alive. But hopefully this should demonstrate that neither our upload, nor our download, nor our plugins either buffer a whole file in memory, nor leak memory in the long run. There are a number of test cases to detect dangling IO streams - and if you want to get really paranoid, run it on Windows, which won't allow you to do things like unlink ;)

It is important to note that the memory usage was a strong point in choosing to use application/octet-stream instead of multipart mime. The latter tends to have libraries that require the whole object - or at least pieces of it - in memory to find the boundaries. Of course, this all assumes you're not in an environment where you need to know the whole Content-Length header a priori...