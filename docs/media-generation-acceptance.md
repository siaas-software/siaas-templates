# AI Video Studio acceptance for RC7.1

Import the [portable preset](../templates/ai-video-studio.json) into a temporary project. Check that both model selections are empty and orchestration and sharing are off. The preset installs no tools or files.

1. On a supported Ubuntu 22.04 x64 desktop with external FFmpeg and ffprobe, enable media processing. Upload two synthetic PNG files to the same assistant.
2. Request photo assembly with their IDs in order. Verify that Deny blocks execution and Ask waits for approval of the exact request. Try a foreign file ID and verify refusal.
3. Approve a valid request. Decode the MP4 and check frame order, duration, dimensions and artifact ownership. Check cancellation, owned staging cleanup and preservation of originals.
4. Confirm that obsolete image and video generation requests produce no output. Existing projects and downloads should remain accessible.

Record the build, host, tool versions, permission decisions and observed results. A catalog check alone cannot establish runtime behavior.
