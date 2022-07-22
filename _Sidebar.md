<details>
  <summary>Overview</summary>

   * [SDK Overview](Home)
   * [What is Localization](What-is-Localization)
   * [Migrating from old version of SDK](Migrating)
</details>
<details> <summary>Manual</summary> 
  <blockQuote>
    <details> <summary> <a href= Examples> Examples </a> </summary>
      <blockQuote>
      <details> <summary> AR </summary> 
        <blockQuote>
        <li><sub><a href = ARFoundation-XRRig> ARFoundation-XRRig </a></sub></li>
        <li><sub><a href = ARFoundation> ARFoundation </a></sub></li>
        </blockQuote>
      </details>
      <details> <summary> RemoteAR </summary> 
        <blockQuote>
        <li><sub><a href = Photosphere> Photosphere </a></sub></li>
        <li><sub><a href = Sample> Sample </a></sub></li              
        </blockQuote>
      </details>      
      <li><sub><a href = SurfaceDetection> Surface Detection </a></sub></li>
      <li><sub><a href = "WorldAnchor"> WorldAnchor </a></sub></li>
      </blockQuote>
    </details>
    <details> <summary> <a href="Extras"> Extras </a> </summary>
      <blockQuote>
        <li><sub><a href = "Using WorldAnchor">WorldAnchor </a></sub></li>          
        <li><sub><a href = UI-Theme>UI Theme </a></sub></li>          
        <li><sub><a href = UI-Locale>UI Locale </a></sub></li>          
        <!-- <li><sub><a href = Sturfee-UI-Theme> Scan Controller </a></sub></li>           -->
      </blockQuote>
    </details>
  </blockQuote>
</details>
 <details>
  <summary>API Reference</summary>
        <blockQuote>
      <details>
        <summary>Sturfee.DigitalTwin </summary>
          <li><a href="VRSession"> VRSession </li>
          <li><a href="VRCamera"> VRCamera </li>
          <li><a href="WebSpacesProvider"> WebSpacesProvider </a></li>
      </details>
    </blockQuote>
    <blockQuote>
      <details>
        <summary>Sturfee.DigitalTwin.Auth </summary>
          <li><a href="AuthManager"> AuthManager</a></li>
      </details>
    </blockQuote>
    <blockQuote>
      <details>
        <summary>Sturfee.DigitalTwin.Tiles </summary>
          <li><a href="DtTileLoader"> DtTileLoader</a></li>
      </details>
    </blockQuote>
    <blockQuote>
      <details>
        <summary>Sturfee.DigitalTwin.CMS </summary>
          <li><a href="CMSLoader"> CMSLoader</a></li>
      </details>
    </blockQuote>
    <blockQuote>
      <details>
        <summary>SturfeeVPS.Networking </summary>
          <blockQuote>
            <details>
              <summary>Mirror </summary>
                <li><a href="SturfeeNetworkManager"> SturfeeNetworkManager</a></li>
                <li><a href="GeoNetworkTransform"> GeoNetworkTransform</a></li>
            </details>
          </blockQuote>
          <blockQuote>
            <details>
              <summary>GameLift </summary>
                <li><a href="GameLiftClient"> GameLiftClient</a></li>
                <li><a href="GameLiftServer"> GameLiftServer</a></li>
                <li><a href="GameLiftAuthenticator"> GameLiftServer</a></li>
            </details>
          </blockQuote>
      </details>
    </blockQuote>
    <blockQuote>
       <details>
        <summary>SturfeeVPS.Core</summary>
          <blockQuote>
          <details>
              <summary>Session</summary>                
                <blockQuote>
                  <li><sub><a href = XRSessionManager> XRSessionManager </a></sub></li>
                  <li><sub><a href = XRSession> XRSession </a></sub></li>
                  <li><sub><a href = XRSessionConfig> XRSessionConfig </a></sub></li>
                  <li><sub><a href = SessionStatus> SessionStatus </a></sub></li>
                </blockQuote>
            </details>
            <details>
              <summary>Events</summary>
                <li><a href = SturfeeEventManager> SturfeeEventManager </a></li>                
            </details> 
            <details>
              <summary>Providers</summary>
                <blockQuote>
                <details>
                  <summary>Interfaces</summary>
                     <li><a href = IGpsProvider> IGpsProvider </a></li>
                     <li><a href = IImuProvider> IImuProvider </a></li>
                     <li><a href = IVideoProvider> IVideoProvider </a></li>
                </details>
                 <details>
                  <summary>Provider Base</summary>
                     <li><a href = GpsProviderBase> GpsProviderBase </a></li>
                     <li><a href = ImuProviderbase> ImuProviderbase </a></li>
                     <li><a href = VideoProviderBase> VideoProviderBase </a></li>
                </details>
                </blockQuote>
            </details>  
            <details>
              <summary>Models</summary>
                <li><a href = GeoLocation> GeoLocation </a></li>
                <li><a href = UtmPosition> UtmPosition </a></li>
                <li><a href = SturfeeConfiguration> SturfeeConfiguration </a></li>
            </details>
            <details>
              <summary>Constants</summary>
                <li><a href = Scan-Properties>  Scan  Properties </a></li>                                         
            </details>          
            <details>
              <summary>Subscription</summary>
                <li><a href = SturfeeSubscriptionManager> SturfeeSubscriptionManager </a></li>
            </details>             
          </blockQuote>
       </details>
       <details>
          <summary>SturfeeVPS.SDK</summary>
            <blockQuote>
                <details>
                <summary>XRSession</summary>
                   <li> <a href = SturfeeXRSession>SturfeeXRSession </a></li>
                   <li> <a href=XRCamera> XRCamera </a></li>
                   <li> <a href=XRPose> XRPose </a></li>
                   <li> <a href=XRLight> XRLight </a></li>
              </details>
              <details>
                <summary>Localization</summary>
                   <li> <a href = LocalizationScanner>LocalizationScanner </a></li>
                   <li> <a href=LocalizationUI> LocalizationUI </a></li>                   
              </details>
              <details>
                <summary>Providers</summary>
                   <li> <a href = Providers>Providers </a></li>                   
                   <li> <a href=Provider-Set> Provider Set </a></li>
              </details>
              <details>
                <summary> Extras </Summary>
                    <li> <a href=SurfaceDetection_> SurfaceDetection </a></li>
                    <li> <a href=WorldAnchor_> WorldAnchor </a></li>
              </details> 
              <details>
                <summary> Utils </Summary>
                    <li> <a href=Converters> Converters </a></li>                   
              </details>              
            </blockQuote>
       </details>
     </blockQuote>
</details> 
