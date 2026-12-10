<script>
    import { base } from '$app/paths';
</script>

<svelte:head>
    <title>Cancellation Policy | Rapid Recovery: Elite Training Center</title>
    <meta name="description" content="Membership Cancellation Policy for Rapid Recovery: Elite Training Center">
</svelte:head>

<div class="legal-page">
    <!-- Hero Section -->
    <section class="legal-hero">
        <div class="legal-hero-content">
            <h1 class="legal-title">Membership Cancellations</h1>
            <p class="legal-subtitle">Rapid Recovery: Elite Training Center</p>
        </div>
    </section>

    <!-- Cancellation Policy Content -->
    <section class="legal-content">
        <div class="legal-container">
            
            <div class="legal-section">
                <h2>We're Sorry to See You Go</h2>
                <p>
                    We want to make sure the cancellation process is smooth and clear for all members.
                </p>
            </div>

            <div class="legal-section highlight-section">
                <h2>Important: How to Cancel Your Membership</h2>
                <div class="cancellation-options">
                    <div class="cancellation-option single-option">
                        <div class="option-content">
                            <h3>Visit the Gym in Person</h3>
                            <p>For standard membership cancellations, please visit Elite Training Center in person and speak with a team member to complete your cancellation request.</p>
                            <div class="location-hours">
                                <strong>Hours of Operation:</strong>
                                <p><strong>Monday – Friday:</strong> 4:00 AM – 10:00 PM</p>
                                <p><strong>Saturday – Sunday:</strong></p>
                                <p>4:00 AM – 8:00 AM — Members Only</p>
                                <p>8:00 AM – 10:00 PM — Open to All</p>
                            </div>
                            <p>Please visit when a team member is available. These are facility access hours.</p>
                        </div>
                    </div>
                </div>
                <p>Nothing in this policy limits cancellation methods or rights available under your membership agreement or applicable law, including written notice by certified mail where applicable. If you enrolled online, please use the remote cancellation method available under your membership agreement or contact us using the email below for assistance completing your cancellation without an in-person visit.</p>
            </div>

            <div class="legal-section">
                <h2>Why This Policy?</h2>
                <p>
                    This policy helps us verify account details securely and ensure there are no misunderstandings during the cancellation process. We want to make sure your request is properly documented and processed in a timely manner.
                </p>
                <p>
                    We appreciate your understanding and thank you for being a part of the Rapid Recovery: Elite Training Center community.
                </p>
            </div>

            <div class="legal-section">
                <h2>Questions?</h2>
                <p>
                    If you have any questions about the cancellation process or your membership, please don't hesitate to reach out to our team. We're here to help.
                </p>
                <div class="contact-info-legal">
                    <p><strong>Location:</strong> 3243 Hamilton Blvd, Allentown, PA 18103</p>
                    <p><strong>Phone:</strong> <a href="tel:+16105549009">(610) 554-9009</a></p>
                    <p><strong>Email:</strong> <a href="mailto:info@rapidrecoveryelite.com">info@rapidrecoveryelite.com</a></p>
                </div>
            </div>

            <div class="legal-back">
                <a href="{base}/" class="btn btn-secondary">Back to Home</a>
                <a href="{base}/#memberships" class="btn btn-primary">View Memberships</a>
            </div>

        </div>
    </section>
</div>

<style>
    .single-option { grid-template-columns: minmax(0, 1fr); }
    .single-option:hover { transform: none; }
</style>
